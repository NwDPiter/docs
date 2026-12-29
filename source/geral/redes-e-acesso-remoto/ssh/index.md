# SSH 

```{toctree}
:maxdepth: 2
:hidden:
socks/index
reverse-ssh/index
port-forwarding/index
sshd-config/index
ssh-agent/index
```

## Casos de uso

Se seu caso for fazer um túnel SOCKS (Proxy)
::::{grid} 3
:::{grid-item-card} 🔍 (O que é SOCKS)
:link: socks/index
:link-type: doc
:shadow: sm
:::
::::

---

Conheçe o Reverse SSH?
::::{grid} 3
:::{grid-item-card} 🔍 (O que é Reverse SSH)
:link: reverse-ssh/index
:link-type: doc
:shadow: sm
:::
::::

---

Já ouviu falar em SSH Port Forwarding?
::::{grid} 3
:::{grid-item-card} 🔍 (O que é Port Forwarding?)
:link: port-forwarding/index
:link-type: doc
:shadow: sm
:::
::::

---

Cansado de digitar a senha da chave toda hora?
::::{grid} 3
:::{grid-item-card} 🔍 (O que é ssh-agent?)
:link: ssh-agent/index
:link-type: doc
:shadow: sm
:::
::::

---

## Porta customizada no cliente (-p vs -P)

No `ssh` a porta é `-p` minúsculo; no `scp` e no `sftp` é `-P` maiúsculo.

| Comando | Define a porta | O que faz o `-p` minúsculo |
|---|---|---|
| `ssh` | `-p PORTA_SSH` | Define a porta |
| `scp` | `-P PORTA_SSH` | Preserva datas e permissões |
| `sftp` | `-P PORTA_SSH` | Preserva datas e permissões |

```bash
ssh -p PORTA_SSH USUARIO@IP_DA_VM
scp -P PORTA_SSH ARQUIVO USUARIO@IP_DA_VM:/CAMINHO_DESTINO
sftp -P PORTA_SSH USUARIO@IP_DA_VM
```

:::{note}
No `scp` e no `sftp`, coloque o `-P` **antes** dos arquivos e do destino.
:::

Para não depender da letra, use `-o Port`, que funciona igual nos três:

```bash
scp -o Port=PORTA_SSH ARQUIVO USUARIO@IP_DA_VM:/CAMINHO_DESTINO
```

Ou deixe fixo no `~/.ssh/config` e use só o apelido (`ssh APELIDO`, `scp ARQUIVO APELIDO:/CAMINHO_DESTINO`):

```sshconfig
Host APELIDO
    HostName IP_DA_VM
    User USUARIO
    Port PORTA_SSH
```

---

## Configurações no `/etc/ssh/sshd_config`

::::{grid} 3
:::{grid-item-card} 🔍 (O que é sshd_config?)
:link: sshd-config/index
:link-type: doc
:shadow: sm
:::
::::