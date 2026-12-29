# SSH-agent

Guarda a chave privada desbloqueada em memória: você digita a senha da chave uma vez por sessão.

## TL;DR

```bash
eval "$(ssh-agent -s)"
ssh-add CHAVE_PRIVADA
ssh-add -l
```

`CHAVE_PRIVADA` é o caminho da chave **sem** `.pub` (ex.: `~/.ssh/id_ed25519`).

:::{tip}
Muitos desktops já iniciam um agente. Se `ssh-add -l` listar chaves ou responder `The agent has no identities.`, pule o `eval`.
:::

---

## Por que usar `eval`?

O `ssh-agent -s` apenas **imprime** os comandos que definem `SSH_AUTH_SOCK` e `SSH_AGENT_PID`.
O `eval` executa essa saída no shell atual; sem ele, o agente roda, mas o `ssh` e o `ssh-add` não sabem onde encontrá-lo.

---

## Flags úteis do `ssh-add`

| Comando | O que faz |
|---|---|
| `ssh-add -l` | Lista as chaves carregadas |
| `ssh-add -t 1h CHAVE_PRIVADA` | Carrega a chave e a remove após 1 hora |
| `ssh-add -d CHAVE_PRIVADA` | Remove uma chave do agente |
| `ssh-add -D` | Remove **todas** as chaves do agente |

`-d` e `-D` só limpam a memória do agente; os arquivos em `~/.ssh` não são apagados.

Para encerrar o agente da sessão:

```bash
eval "$(ssh-agent -k)"
```

---

## Carregar a chave automaticamente

Com `AddKeysToAgent` no `~/.ssh/config`, a chave entra no agente no primeiro uso, sem `ssh-add` manual:

```sshconfig
Host *
    AddKeysToAgent yes
```

Também aceita um tempo de vida, como `AddKeysToAgent 1h`. O agente ainda precisa estar rodando.

---

## Erros comuns

| Mensagem | Solução |
|---|---|
| `Could not open a connection to your authentication agent.` | Rode `eval "$(ssh-agent -s)"` neste terminal |
| `The agent has no identities.` | Rode `ssh-add CHAVE_PRIVADA` |
| `UNPROTECTED PRIVATE KEY FILE!` | Rode `chmod 600 CHAVE_PRIVADA` |

:::{warning}
Evite `ssh -A` (encaminhar o agente) em servidores que você não controla: o root de lá consegue usar suas chaves enquanto a sessão durar. Para saltos, prefira `ssh -J`.
:::
