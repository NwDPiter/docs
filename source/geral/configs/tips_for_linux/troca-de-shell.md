# Alterando o Shell Padrão

Guia prático para alternar o interpretador de comandos (como `bash`, `zsh`, `fish`, entre outros) tanto na sessão atual quanto de forma definitiva.

## Resumo Rápido (Copiar e Colar)

### 1. Troca Temporária (Apenas sessão atual)

```bash
# Substitui o shell atual pelo desejado (ex: bash ou zsh)
exec bash
```

### 2. Troca Permanente (Shell de Login)

```bash
# 1. Verifique o caminho do shell desejado e se ele está listado no sistema
which bash
cat /etc/shells

# 2. Altere o shell do seu usuário atual (substitua o caminho pelo shell desejado)
chsh -s /bin/bash

# Ou altere para outro usuário específico (requer sudo)
sudo usermod -s /bin/bash nome_do_usuario
```

> **Nota:** Para que a alteração permanente tenha efeito, encerre a sessão atual (*logout*) e faça login novamente.

---

## Explicação Detalhada e Dicas

### Como funciona a troca temporária?

Ao digitar apenas o nome de um novo shell (por exemplo, `zsh` ou `bash`), o sistema abre uma *subshell* dentro do terminal atual. Isso significa que você precisará digitar `exit` duas vezes para fechar o terminal.

Ao utilizar o prefixo `exec` (ex: `exec zsh`), o processo do shell antigo é completamente substituído pelo novo, mantendo apenas uma sessão ativa.

### Passo a passo da alteração permanente

1. **Validação do caminho (`which` e `/etc/shells`):**
   Os caminhos mais comuns são `/bin/bash`, `/usr/bin/bash`, `/bin/zsh` ou `/usr/bin/zsh`. O comando `chsh` só aceita caminhos que estejam explicitamente registrados no arquivo `/etc/shells` por questões de segurança.
2. **Alteração via `chsh` ou `usermod`:**
   * `chsh -s <caminho>`: Altera o shell do usuário que executou o comando (solicitará a senha do usuário).
   * `sudo usermod -s <caminho> <usuario>`: Ideal para scripts de automação ou administradores alterando o perfil de terceiros.
3. **Verificação pós-login:**
   Após sair e entrar novamente no sistema, confirme se a mudança foi aplicada:
   ```bash
   echo $SHELL
   grep $USER /etc/passwd
   ```
   A saída deve exibir o caminho do novo shell ao final da linha correspondente ao seu usuário.

### Solução de Problemas Comuns

:::{warning}
**Erro `chsh: /caminho/do/shell is an invalid shell`:**
O caminho informado não consta em `/etc/shells`. Adicione o caminho exato retornado pelo comando `which <shell>` ao arquivo `/etc/shells` antes de rodar o `chsh`:
```bash
which zsh | sudo tee -a /etc/shells
```
:::

:::{tip}
**Ambientes em Contêineres (Docker/Alpine):**
Imagens minimalistas geralmente vêm apenas com o `sh` instalado. Antes de trocar o shell, instale o pacote desejado:
* **Alpine:** `apk add --no-cache bash` (ou `zsh`)
* **Debian/Ubuntu:** `apt-get update && apt-get install -y bash` (ou `zsh`)
:::