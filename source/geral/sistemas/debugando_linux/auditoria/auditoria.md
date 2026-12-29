# Guia de Auditoria: Reboots, Shutdowns, RAM e Logins no Linux (`systemd`)

Este documento reúne os comandos essenciais para diagnosticar reinicializações inesperadas, esgotamento de memória (OOM), desligamentos programados e auditoria de acessos em servidores Linux.

> **Sistemas Operacionais Compatíveis:**  
> Este guia aplica-se a todas as distribuições Linux modernas baseadas em **`systemd`**, incluindo:
> * **Família Debian:** Ubuntu, Debian, Linux Mint, Kali Linux.
> * **Família Red Hat (RHEL):** Red Hat Enterprise Linux, CentOS, AlmaLinux, Rocky Linux, Oracle Linux, Fedora.
> * **Nuvem & Corporativo:** Amazon Linux 2, Amazon Linux 2023, SUSE Linux Enterprise (SLES), openSUSE.

---

## 1. Visão Geral e Histórico Rápido (`last`)

Antes de analisar os logs detalhados, verifique a linha do tempo resumida de inicializações e desligamentos do servidor:

```bash
last -x | head -n 20
```
* **`reboot`**: Registra o momento exato em que o sistema subiu.
* **`shutdown`**: Registra um desligamento limpo.
* **Atenção:** Se houver dois eventos `reboot` seguidos sem um `shutdown` entre eles, o servidor sofreu uma queda brusca (falta de energia, *hard reset* no painel da nuvem ou *kernel panic*).

---

## 2. Investigando o Boot Anterior (`journalctl`)

O parâmetro `-b -1` instrui o `journalctl` a ler os logs exatamente da execução **anterior** ao boot atual.  
*(Dica: Para investigar dois boots atrás, use `-b -2`, e assim por diante).*

### 2.1. Verificar falta de memória RAM (OOM Killer)
Verifica se o kernel encerrou processos ou forçou uma reinicialização por esgotamento de memória:

```bash
sudo journalctl -b -1 -k | grep -iE "oom|out of memory|killed process"
```
* **Com resultado:** Confirma falta de RAM. O log exibirá o nome e o PID do processo que consumiu a memória antes da queda.
* **Sem resultado:** O reinício não foi causado pelo *Out Of Memory Killer* do kernel.

### 2.2. Identificar a causa do Reboot, Shutdown ou Power
Filtra eventos de gerenciamento de energia, sessões de login e comandos administrativos de reinicialização:

```bash
sudo journalctl -b -1 | grep -iE "reboot|shutdown|power|systemd-logind|sudo" | tail -n 40
```

**Tabela de Interpretação de Logs:**

| Mensagem no Log | Significado / Causa Raiz |
| :--- | :--- |
| `sudo: user : ... COMMAND=/usr/sbin/reboot` | Um usuário executou o comando manualmente via terminal. |
| `systemd-logind: Power key pressed` ou `ACPI` | O botão de desligar/reiniciar foi acionado pelo painel da nuvem (AWS, Azure, GCP) ou hypervisor. |
| `unattended-upgrades` ou `needrestart` | O próprio sistema operacional reiniciou após aplicar atualizações automáticas de segurança ou kernel. |
| *Logs param abruptamente sem `systemd-shutdown`* | Queda brusca (*hard reset*), falha de hardware ou limite de recursos estourado no host físico. |

### 2.3. Filtrar apenas erros críticos do boot anterior
Remove logs informativos e exibe somente falhas graves (`err`, `crit`, `alert`, `emerg`):

```bash
sudo journalctl -b -1 -p 3
```

---

## 3. Auditoria de Logins e Rastreamento de IP (SSH)

Caso identifique que um usuário reiniciou o servidor ou acessou a máquina em horário suspeito, utilize os comandos abaixo para rastrear a origem da conexão.

### 3.1. Buscar conexões SSH via `journalctl`
Lista logins aceitos, falhas de autenticação e abertura de sessões no boot anterior:

```bash
sudo journalctl -b -1 -u ssh -u sshd | grep -iE "accepted|failed|session opened"
```

### 3.2. Buscar nos arquivos de autenticação (`/var/log/`)
Caso precise consultar o histórico tradicional em texto plano, o caminho do arquivo varia conforme a família da distribuição:

* **Ubuntu / Debian:**
  ```bash
  sudo grep -iE "accepted publickey|accepted password|session opened" /var/log/auth.log | tail -n 20
  ```
* **Red Hat / CentOS / AlmaLinux / Rocky / Amazon Linux:**
  ```bash
  sudo grep -iE "accepted publickey|accepted password|session opened" /var/log/secure | tail -n 20
  ```
* **O que observar:** O log mostrará o **usuário**, o **IP público de origem**, a **porta** e a **assinatura da chave SSH** (`SHA256:...`) utilizada.

### 3.3. Verificar histórico de comandos do usuário
Exibe os últimos comandos digitados na sessão do `root` *(para outros usuários, substitua pelo caminho `/home/nome_usuario/.bash_history`)*:

```bash
sudo tail -n 50 /root/.bash_history
```
*(Nota: O histórico só é gravado em disco quando a sessão do terminal é encerrada normalmente).*

---

## 4. Boas Práticas de Prevenção e Governança

1. **Garantir logs persistentes:** Em algumas distribuições, o `journalctl` armazena logs apenas na memória RAM e os apaga ao reiniciar. Para garantir que os registros sobrevivam a reboots, execute:
   ```bash
   sudo mkdir -p /var/log/journal
   sudo systemctl restart systemd-journald
   ```
2. **Desabilitar login direto como `root`:** Exija que administradores acessem o servidor com usuários nominais (ex: `joao`, `maria`) antes de elevar privilégios com `sudo`. Isso garante rastreabilidade individual em caso de incidentes.
3. **Configurar Swap e Monitoramento:** Em instâncias na nuvem com pouca RAM, configure um arquivo de `swap` e alertas de uso de memória para evitar quedas abruptas por OOM.
