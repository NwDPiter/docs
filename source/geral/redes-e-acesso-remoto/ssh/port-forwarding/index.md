# SSH Port Forwarding: Via Bastion e Acesso Direto

## 1. Objetivo

O encaminhamento local de portas (`-L`) permite que um administrador acesse aplicações web internas (como painéis administrativos, APIs ou interfaces HTTP) diretamente pelo `localhost` da estação de trabalho, sem necessidade de expor portas HTTP no firewall ou configurar proxies reversos no Nginx.

Este guia cobre dois cenários operacionais:
1. **Via Bastion Host (`-J`) sobre Túnel Reverso:** quando a aplicação está em uma VM isolada atrás de NAT/firewall e depende de um servidor intermediário na nuvem.
2. **Acesso Direto (sem Jump):** quando a máquina de destino possui IP acessível diretamente pela rede ou VPN, dispensando saltos intermediários.

---

## 2. Arquitetura (Cenário A — Via Bastion sobre Túnel Reverso)

Neste cenário, temos três pontos envolvidos:

- **Estação do Administrador (Local):** máquina externa de onde o navegador será utilizado para acessar a interface web.
- **VM N (Bastion / Nuvem):** servidor intermediário com IP público que mantém a porta `2222` vinculada ao túnel reverso em sua interface local (`127.0.0.1:2222`).
- **VM C (Servidor Interno):** máquina localizada em rede privada que hospeda a aplicação web na porta `PORTA_DA_APP` e mantém uma conexão SSH reversa ativa com a VM N.

### Diagrama de conexão

```{mermaid}
flowchart TB
    subgraph LOCAL["Estação do Administrador"]
        BROWSER["Navegador Web<br/>http://127.0.0.1:8080"]
        CLIENT["Cliente SSH Local<br/>Escuta :8080"]
    end

    subgraph CLOUD["Internet / Nuvem"]
        N["VM N — Bastion Host<br/>IP público | Túnel reverso 127.0.0.1:2222"]
    end

    subgraph PRIVATE["Rede Interna"]
        C["VM C — Servidor Interno<br/>SSH :22 | App Web :PORTA_DA_APP"]
    end

    BROWSER -->|"1. Requisição HTTP local"| CLIENT
    CLIENT -->|"2. Salto SSH (-J)"| N
    N -->|"3. Encaminha via túnel reverso (:2222)"| C
    C -->|"4. Entrega tráfego na aplicação"| C
```

**Fluxo de comunicação:**

1. O administrador executa o comando SSH com salto (`-J`) e encaminhamento local (`-L`), abrindo a porta `8080` na própria estação de trabalho.
2. O cliente SSH autentica-se na **VM N** e, a partir dela, conecta-se à porta `127.0.0.1:2222` (túnel reverso da **VM C**).
3. Todo o tráfego enviado para `127.0.0.1:8080` na estação local é encapsulado pelo túnel SSH e entregue diretamente em `127.0.0.1:PORTA_DA_APP` dentro da **VM C**.
4. O administrador acessa a aplicação pelo navegador através de `http://127.0.0.1:8080`.

---

## 3. Pré-requisitos na VM N e na VM C (Cenário A)

Diferente da exposição pública de portas, esta abordagem exige apenas o encaminhamento TCP padrão habilitado no servidor intermediário, mantendo a porta do túnel reverso restrita ao endereço de loopback (`127.0.0.1`) da **VM N**:

- **Na VM N:** o serviço OpenSSH deve permitir encaminhamento TCP (`AllowTcpForwarding yes` ou `local`). A porta `2222` **não** precisa ser liberada no firewall externo (`ufw`), pois o acesso ocorre internamente após o salto SSH.
- **Na VM C:** o túnel reverso para a **VM N** deve estar ativo (`ssh -N -R 127.0.0.1:2222:127.0.0.1:22 usuario_N@IP_DA_VM_N`) e a aplicação web deve estar escutando na `PORTA_DA_APP`.

:::{seealso}
**Se o túnel for recusado:** [sshd_config](../sshd-config/index) mostra exemplos de `AllowTcpForwarding`. Para administrar regras de firewall quando a conexão SSH não alcança o host, consulte [UFW](../../../sistemas/ufw/index). São referências de diagnóstico; os exemplos de túnel podem ser acompanhados sem lê-las antes.
:::

---

## 4. Criando o túnel via Bastion na estação do administrador (Cenário A)

Na máquina local do administrador, execute:

```bash
ssh -J usuario_N@IP_DA_VM_N -p 2222 -L 8080:127.0.0.1:PORTA_DA_APP -N -f usuario_C@127.0.0.1
```

### Descrição dos parâmetros

| Parâmetro | Descrição |
|---|---|
| `ssh` | Executa o cliente SSH na estação local. |
| `-J usuario_N@IP_DA_VM_N` | Define a **VM N** como *Jump Host* (ponte inicial da conexão). |
| `-p 2222` | Especifica a porta do túnel reverso na interface local da **VM N** que aponta para o SSH da **VM C**. |
| `-L` | Cria um encaminhamento local de portas (*Local Port Forwarding*). |
| `8080` | Porta local aberta na estação do administrador para receber requisições do navegador. |
| `127.0.0.1:PORTA_DA_APP` | Endereço e porta de destino vistos a partir de dentro da **VM C**. |
| `-N` | Não executa comandos remotos; mantém apenas o encaminhamento ativo. |
| `-f` | Envia o processo SSH para segundo plano (*background*) após a autenticação. |
| `usuario_C@127.0.0.1` | Usuário da **VM C** e endereço local da **VM N** onde o túnel reverso está escutando. |

**Importante:** o endereço `127.0.0.1` dentro da flag `-L 8080:127.0.0.1:PORTA_DA_APP` é resolvido sob a perspectiva da **VM C** (destino final do salto), e não da estação local nem da **VM N**.

---

## 5. Cenário B — Port Forwarding Direto (Sem Jump Host)

Quando a máquina que hospeda a aplicação (**VM Destino**) já possui conectividade SSH direta a partir da estação do administrador (seja via IP público, rede local ou túnel VPN como WireGuard/OpenVPN), o parâmetro `-J` e o túnel reverso são dispensados.

### Arquitetura e Diagrama de Conexão

```{mermaid}
flowchart TB
    subgraph LOCAL["Estação do Administrador"]
        BROWSER["Navegador Web<br/>http://127.0.0.1:8080"]
        CLIENT["Cliente SSH Local<br/>Escuta :8080"]
    end

    subgraph TARGET["Rede Acessível / VPN / Nuvem"]
        DEST["VM Destino<br/>IP Direto | SSH :22 | App Web :PORTA_DA_APP"]
    end

    BROWSER -->|"1. Requisição HTTP local"| CLIENT
    CLIENT -->|"2. Conexão SSH Direta (-L)"| DEST
    DEST -->|"3. Entrega tráfego na aplicação"| DEST
```

### Pré-requisitos na VM Destino

- Acesso SSH direto (porta `22` ou porta SSH customizada) liberado no firewall para o IP do administrador ou interface da VPN.
- Encaminhamento TCP habilitado no `/etc/ssh/sshd_config` (`AllowTcpForwarding yes` ou `local`).
- Aplicação web escutando em `127.0.0.1:PORTA_DA_APP` (ou `0.0.0.0:PORTA_DA_APP`) na **VM Destino**.

### Criando o túnel direto na estação do administrador

Na máquina local do administrador, execute:

```bash
ssh -L 8080:127.0.0.1:PORTA_DA_APP -N -f usuario_destino@IP_DA_VM_DESTINO
```

*(Caso o servidor SSH da máquina de destino utilize uma porta diferente da `22`, adicione `-p PORTA_SSH` ao comando.)*

| Parâmetro | Descrição |
|---|---|
| `ssh` | Executa o cliente SSH na estação local. |
| `-L 8080:127.0.0.1:PORTA_DA_APP` | Mapeia a porta `8080` local para a `PORTA_DA_APP` vista a partir do `localhost` da **VM Destino**. |
| `-N` | Não abre shell interativo; mantém apenas o redirecionamento de porta ativo. |
| `-f` | Envia o túnel SSH para segundo plano (*background*) após a autenticação. |
| `usuario_destino@IP_DA_VM_DESTINO` | Credencial e endereço IP direto da máquina onde a aplicação está hospedada. |

> **Variação (Pivoting na sub-rede remota):** Se a aplicação não estiver rodando na própria **VM Destino**, mas em outro equipamento interno acessível por ela (ex.: painel de um roteador ou banco em `192.168.1.50`), basta substituir o IP interno no parâmetro `-L`:
> ```bash
> ssh -L 8080:192.168.1.50:PORTA_DA_APP -N -f usuario_destino@IP_DA_VM_DESTINO
> ```

---

## 6. Acessando a aplicação no navegador

Com o túnel ativo em segundo plano (seja pelo Cenário A ou B), abra o navegador na estação do administrador e acesse:

```text
http://127.0.0.1:8080
```

Caso utilize roteamento por container no navegador (como Sidebery e regras baseadas em domínio `local.*`), é possível mapear um alias no arquivo `/etc/hosts` local:

```text
127.0.0.1   local.appc
```

Com esse registro, a aplicação passa a responder diretamente em `http://local.appc:8080`.

---

## 7. Validando e encerrando o túnel

Na estação do administrador, verifique se a porta local `8080` está escutando:

```bash
ss -lntp | grep 8080
```

Resultado esperado:

```text
LISTEN 0 128 127.0.0.1:8080 0.0.0.0:* users:(("ssh",pid=12345,fd=4))
```

Teste a resposta HTTP da aplicação interna diretamente pelo terminal:

```bash
curl -I http://127.0.0.1:8080
```

Para encerrar o túnel em segundo plano quando finalizar o uso, encerre o PID exibido pelo comando `ss`:

```bash
kill 12345
```

---

## 8. Considerações de segurança

- **Isolamento do túnel reverso (Cenário A):** vincule a porta `2222` apenas a `127.0.0.1` na **VM N** em vez de `0.0.0.0`, impedindo tentativas externas de conexão direta na porta do túnel.
- **Autenticação por chave:** utilize pares de chaves SSH com agente ([`ssh-agent`](../ssh-agent/index)) para evitar digitação repetida de senhas e desabilite autenticação por senha (`PasswordAuthentication no`) nos servidores expostos.
- **Bind estrito na estação local:** ao omitir o endereço de bind antes de `8080` no parâmetro `-L`, o SSH vincula a porta apenas a `127.0.0.1`, impedindo que outras máquinas da sua rede local acessem a aplicação encaminhada.
- **Superfície de ataque reduzida:** em ambos os cenários, evita-se abrir portas HTTP/HTTPS diretamente no firewall da nuvem ou criar *virtual hosts* temporários no Nginx apenas para fins administrativos.

---

## 9. Considerações finais

O encaminhamento local via SSH (`-L`) padroniza o acesso administrativo a serviços internos em ambos os cenários: quando há isolamento completo de rede, o salto `-J` aproveita um túnel reverso existente; quando há conectividade direta ou VPN, a conexão direta reduz a latência e simplifica o comando. Em ambos os casos, a aplicação permanece protegida contra exposição pública na internet.