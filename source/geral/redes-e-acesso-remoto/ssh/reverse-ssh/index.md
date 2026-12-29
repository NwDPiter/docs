# Reverse SSH Tunnel 

## 1. Objetivo

O Reverse SSH Tunnel permite que uma máquina localizada em uma rede privada seja acessada remotamente por uma máquina externa, mesmo quando não possui IP público ou portas de entrada liberadas.

Para isso, a máquina interna estabelece uma conexão SSH de saída com uma VM na nuvem, disponibilizando uma porta nessa VM para receber conexões externas.

## 2. Arquitetura

Neste cenário, temos duas máquinas:

- **VM Interna:** servidor localizado em uma rede privada, que desejamos acessar.
- **VM na Nuvem:** servidor com IP público, responsável por receber o túnel SSH e disponibilizar uma porta para acesso à máquina interna.

### Diagrama de conexão

```{mermaid}
flowchart TB
    subgraph CLOUD["Internet / Nuvem"]
        Y["VM Y — Servidor na nuvem<br/>IP público"]
    end

    subgraph PRIVATE["Rede interna"]
        X["VM X — Servidor interno<br/>SSH :22"]
    end

    X -->|"1. Conexão SSH de saída"| Y
    Y -->|"2. Disponibiliza porta :2222"| Y
    Y -->|"3. Encaminha conexão para X:22"| X

    ADMIN["Administrador externo"] -->|"4. SSH para VM Y:2222"| Y
```

**Fluxo de comunicação:**

1. A VM interna inicia uma conexão SSH com a VM na nuvem.
2. A conexão estabelece um túnel reverso e disponibiliza a porta 2222 na VM da nuvem.
3. Quando uma conexão chega à porta 2222, ela é encaminhada para a porta 22 da VM interna.
4. O administrador acessa a VM interna utilizando o IP público da VM na nuvem e a porta 2222.

## 3. Configuração da VM na nuvem

A VM na nuvem precisa possuir o servidor OpenSSH instalado e permitir encaminhamento reverso de portas.

Edite o arquivo:

```bash
sudo nano /etc/ssh/sshd_config
```

Configure:

```sshconfig
AllowTcpForwarding remote
GatewayPorts clientspecified
```

Descrição:

- `AllowTcpForwarding remote`: permite encaminhamento reverso de portas.
- `GatewayPorts clientspecified`: permite que a porta encaminhada seja disponibilizada em interfaces externas, conforme solicitado pelo cliente SSH.

Reinicie o serviço:

```bash
sudo systemctl restart ssh
```

Libere a porta 2222 no firewall da VM na nuvem:

```bash
sudo ufw allow 2222/tcp
```

Também verifique se as regras de firewall da própria provedora de nuvem permitem essa conexão.

## 4. Criando o túnel na VM interna

Na VM interna, execute:

```bash
ssh -N -R 0.0.0.0:2222:127.0.0.1:22 usuario@IP_PUBLICO_VM_Y
```

### Descrição dos parâmetros

| Parâmetro | Descrição |
|---|---|
| `ssh` | Executa o cliente SSH. |
| `-N` | Não executa comandos na máquina remota; mantém apenas o túnel. |
| `-R` | Cria um encaminhamento reverso de portas. |
| `0.0.0.0` | Disponibiliza a porta em todas as interfaces da VM na nuvem. |
| `2222` | Porta que receberá as conexões na VM na nuvem. |
| `127.0.0.1` | Endereço local da VM interna para onde o tráfego será encaminhado. |
| `22` | Porta do serviço SSH da VM interna. |
| `usuario` | Usuário utilizado para autenticação na VM na nuvem. |
| `IP_PUBLICO_VM_Y` | Endereço público da VM na nuvem. |

**Importante:** o primeiro `0.0.0.0` representa o endereço de escuta na VM na nuvem. Já o `127.0.0.1:22` representa o serviço SSH da VM interna.

O túnel permanecerá ativo enquanto a conexão SSH estiver estabelecida.

## 5. Acessando a VM interna

A partir da máquina externa, execute:

```bash
ssh usuario_vm_x@IP_PUBLICO_VM_Y -p 2222
```

Nesse momento, a conexão será encaminhada pela VM na nuvem até o servidor SSH da VM interna.

- `usuario_vm_x`: usuário SSH existente na VM interna.
- `IP_PUBLICO_VM_Y`: endereço público da VM na nuvem.
- `-p 2222`: porta disponibilizada pelo túnel reverso.

:::{tip}
Para transferir arquivos pelo túnel, a porta é `-P` **maiúsculo**:

```bash
scp -P 2222 ARQUIVO usuario_vm_x@IP_PUBLICO_VM_Y:/CAMINHO_DESTINO
sftp -P 2222 usuario_vm_x@IP_PUBLICO_VM_Y
```
:::

## 6. Validando o túnel

Na VM na nuvem, verifique se a porta está escutando:

```bash
sudo ss -lntp | grep 2222
```

Resultado esperado:

```text
LISTEN 0 128 0.0.0.0:2222 0.0.0.0:*
```

Na máquina externa, teste a conexão:

```bash
ssh -v usuario_vm_x@IP_PUBLICO_VM_Y -p 2222
```

## 7. Considerações de segurança

- Utilize autenticação por chave SSH.
- Restrinja a porta 2222 aos IPs autorizados no firewall.
- Utilize um usuário dedicado para estabelecer o túnel.
- Não exponha portas administrativas desnecessariamente.
- Mantenha os serviços SSH atualizados.
- Considere utilizar `systemd` ou `autossh` caso precise manter o túnel ativo após quedas de conexão.

## 8. Considerações finais

O Reverse SSH Tunnel permite estabelecer acesso remoto a uma máquina interna utilizando uma conexão de saída para uma VM com IP público.

A principal vantagem é não precisar disponibilizar diretamente o serviço SSH da máquina interna na internet ou realizar redirecionamento de portas no roteador da rede privada.