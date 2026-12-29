# Hardening de Usuários no (`sshd_config`)

## 1. Objetivo

O bloco condicional `Match` no arquivo `/etc/ssh/sshd_config` permite aplicar políticas de segurança e restrições granulares por usuário, grupo, endereço IP ou host, sem alterar o comportamento padrão dos administradores do servidor.

Esta documentação detalha duas configurações práticas voltadas ao princípio do menor privilégio (*Least Privilege*):

- **Perfil SFTP Enjaulado (`Match User teste2`):** restringe o usuário exclusivamente à transferência de arquivos dentro de um diretório isolado (`chroot`), bloqueando acesso ao shell e qualquer tipo de encaminhamento de rede.
- **Perfil Bastion / Jump Host (`Match User teste`):** permite que o usuário atue exclusivamente como ponte para túneis SSH (`-J`, `-L`, `-D`), impedindo a abertura de terminal interativo (`TTY`) ou execução de comandos no servidor intermediário.

---

## 2. Arquitetura dos Perfis

```{mermaid}
flowchart LR
    subgraph CLIENTS["Conexões de Entrada"]
        U2["Usuário: teste2<br/>Cliente SFTP"]
        U1["Usuário: teste<br/>Salto SSH (-J / -L)"]
    end

    subgraph SSHD["Servidor OpenSSH (/etc/ssh/sshd_config)"]
        M2["Match User teste2<br/>internal-sftp + Chroot"]
        M1["Match User teste<br/>AllowTcpForwarding + PermitTTY no"]
    end

    subgraph RESOURCES["Recursos Permitidos"]
        DIR["/srv/sftp/arquivos-demo<br/>(Acesso restrito a arquivos)"]
        NET["Rede Interna / Túneis TCP<br/>(Sem acesso ao shell local)"]
    end

    U2 --> M2 --> DIR
    U1 --> M1 --> NET
```

---

## 3. Perfil 1: Usuário SFTP Restrito (`Chroot` + `internal-sftp`)

Configuração aplicada:

```sshconfig
Match User teste2
    ForceCommand internal-sftp
    PasswordAuthentication yes
    ChrootDirectory /srv/sftp/arquivos-demo
    PermitTunnel no
    AllowAgentForwarding no
    AllowTcpForwarding no
    X11Forwarding no
```

### Detalhamento das diretivas

| Diretiva | Valor | Função e Impacto na Segurança |
|---|---|---|
| `Match User teste2` | `teste2` | Inicia o bloco condicional. Todas as regras abaixo se aplicam **exclusivamente** ao usuário `teste2`. |
| `ForceCommand internal-sftp` | `internal-sftp` | Ignora qualquer comando enviado pelo cliente ou shell definido no `/etc/passwd`, forçando a execução do subsistema SFTP embutido no próprio processo `sshd`. Necessário para funcionar com `ChrootDirectory` sem precisar copiar binários (`/bin/sh`, `/usr/lib/sftp-server`) para dentro da jaula. |
| `PasswordAuthentication yes` | `yes` | Habilita autenticação por senha especificamente para este usuário, mesmo que a autenticação por senha esteja desabilitada globalmente no servidor (`PasswordAuthentication no`). |
| `ChrootDirectory` | `/srv/sftp/arquivos-demo` | Isola o sistema de arquivos do usuário. Para o `teste2`, o diretório `/srv/sftp/arquivos-demo` passa a ser a raiz (`/`) do sistema, impedindo a navegação para diretórios superiores (`/etc`, `/var`, `/home`). |
| `PermitTunnel no` | `no` | Bloqueia a criação de interfaces de rede virtuais `tun`/`tap` (VPN sobre SSH). |
| `AllowAgentForwarding no` | `no` | Impede o encaminhamento do agente SSH através desta sessão. Para entender o agente no cliente, consulte [SSH-agent](../ssh-agent/index) (complementar). |
| `AllowTcpForwarding no` | `no` | Bloqueia completamente túneis de portas (`-L`, `-R`, `-D`) e saltos (`-J`), impedindo que o usuário use o servidor como ponte de rede. Veja [SSH Port Forwarding](../port-forwarding/index) para os conceitos de túnel (complementar). |
| `X11Forwarding no` | `no` | Desativa o encaminhamento de aplicações gráficas (X11). |

### Regra crítica de permissões para `ChrootDirectory`

O daemon OpenSSH recusa a conexão (`fatal: bad ownership or modes for chroot directory`) caso a hierarquia do diretório `Chroot` não siga estritamente estas regras:

1. O diretório alvo (`/srv/sftp/arquivos-demo`) e **todos** os diretórios acima dele (`/srv`, `/srv/sftp`) devem pertencer ao usuário `root:root`.
2. Nenhum outro usuário ou grupo pode ter permissão de escrita nesses diretórios (permissão máxima `755`).
3. Para que o usuário `teste2` consiga enviar ou editar arquivos, crie uma subpasta interna com propriedade dele:

```bash
sudo chown root:root /srv/sftp/arquivos-demo
sudo chmod 755 /srv/sftp/arquivos-demo
sudo mkdir -p /srv/sftp/arquivos-demo/dados
sudo chown teste2:teste2 /srv/sftp/arquivos-demo/dados
```

### O que mais pode ser feito neste perfil?

- **Bloquear execução de arquivos enviados:** montar a partição ou subdiretório com `noexec` ou ajustar a máscara de criação de arquivos diretamente no `ForceCommand`:
  ```sshconfig
  ForceCommand internal-sftp -u 0027
  ```
  *(O parâmetro `-u 0027` define um `umask` que remove permissões de execução e leitura pública de novos arquivos enviados).*
- **Restringir por origem de IP:** combinar usuário e rede de origem no cabeçalho do bloco:
  ```sshconfig
  Match User teste2 Address 200.137.2.0/24,10.214.0.0/16
  ```
- **Aplicar a múltiplos usuários via grupo:** substituir `Match User teste2` por `Match Group sftp_users` para gerenciar permissões de equipe sem editar o `sshd_config` a cada novo usuário.

---

## 4. Perfil 2: Usuário Bastion / Jump Host (`ProxyJump` e Túneis)

Configuração aplicada:

```sshconfig
Match User teste
    AllowTcpForwarding yes
    X11Forwarding no
    PermitTunnel no
    GatewayPorts no
    AllowAgentForwarding no
    PermitTTY no
    ForceCommand echo "Acesso restrito apenas para Jump Host"
```

### Detalhamento das diretivas

| Diretiva | Valor | Função e Impacto na Segurança |
|---|---|---|
| `Match User teste` | `teste` | Aplica as restrições exclusivamente ao usuário `teste`. |
| `AllowTcpForwarding yes` | `yes` | Permite que o usuário estabeleça encaminhamento de portas TCP (`-L`, `-R`, `-D`) e seja utilizado como *Jump Host* (`ssh -J teste@servidor`). |
| `X11Forwarding no` | `no` | Bloqueia encaminhamento gráfico X11. |
| `PermitTunnel no` | `no` | Impede criação de túneis de camada 2/3 (`tun`/`tap`). |
| `GatewayPorts no` | `no` | Garante que, caso o usuário crie um túnel reverso (`-R`), a porta fique vinculada exclusivamente a `127.0.0.1` no servidor, nunca em `0.0.0.0`. |
| `AllowAgentForwarding no` | `no` | Impede que o agente SSH fique exposto no servidor intermediário (com `-J`, o cliente local autentica diretamente no destino final sem precisar encaminhar o agente). |
| `PermitTTY no` | `no` | Impede a alocação de um pseudo-terminal interativo (`bash`, `zsh`, `sh`). |
| `ForceCommand echo "..."` | `echo "..."` | Caso o usuário tente abrir uma sessão direta (`ssh teste@servidor`) ou executar um comando remoto (`ssh teste@servidor id`), o servidor exibe a mensagem e encerra a conexão imediatamente, sem afetar o encaminhamento TCP (`-N` ou `-J`). |

### O que mais pode ser feito neste perfil?

- **Restringir exatamente para quais hosts/portas o salto pode ir (`PermitOpen`):** por padrão, `AllowTcpForwarding yes` permite que o usuário `teste` encaminhe tráfego para qualquer IP/porta alcançável pelo Bastion. Para limitar o salto apenas a destinos específicos (ex: porta `22` de uma VM interna ou porta `2222` de um túnel reverso):
  ```sshconfig
  Match User teste
      AllowTcpForwarding yes
      PermitOpen 127.0.0.1:2222 10.214.0.98:22
  ```
- **Permitir apenas encaminhamento local/salto e bloquear túneis reversos:** trocar `AllowTcpForwarding yes` por:
  ```sshconfig
  AllowTcpForwarding local
  ```
  *(Isso permite `-L`, `-D` e `-J`, mas impede que o usuário abra portas de escuta `-R` no Bastion).*
- **Desativar senha e exigir chave pública:** adicionar `PasswordAuthentication no` dentro do bloco `Match User teste` para garantir que o Bastion só aceite chaves criptográficas.
- **Restringir tentativas e sessões simultâneas:**
  ```sshconfig
  MaxSessions 5
  MaxAuthTries 3
  ```

---

## 5. Ordem de Precedência e Validação

### Regra de ouro do `sshd_config`

Os blocos `Match` **devem ficar sempre no final** do arquivo `/etc/ssh/sshd_config`. Todas as diretivas declaradas após uma linha `Match` pertencem àquele bloco até que outro `Match` seja iniciado. Configurações globais precisam ficar acima do primeiro `Match`.

### Checklist de validação antes de reiniciar o serviço

1. **Testar a sintaxe do arquivo** (evita perda de acesso caso haja erro de digitação):
   ```bash
   sudo sshd -t
   ```
   *(Se não retornar nenhuma saída, a sintaxe está válida).*

2. **Inspecionar a configuração efetiva calculada para cada usuário:**
   ```bash
   sudo sshd -T -C user=teste2 | grep -E "forcecommand|chrootdirectory|allowtcpforwarding"
   sudo sshd -T -C user=teste | grep -E "forcecommand|permittty|allowtcpforwarding|permitopen"
   ```

3. **Aplicar as alterações sem derrubar sessões ativas:**
   ```bash
   sudo systemctl reload ssh
   ```

4. **Testar os bloqueios na prática:**
   - Para `teste2`: `ssh teste2@servidor` deve ser recusado (`This service allows sftp connections only`), enquanto `sftp teste2@servidor` deve conectar na raiz `/` correspondente a `/srv/sftp/arquivos-demo`.
   - Para `teste`: `ssh teste@servidor` deve exibir `"Acesso restrito apenas para Jump Host"` e desconectar, enquanto `ssh -J teste@servidor usuario_destino@ip_interno` deve concluir o salto normalmente.