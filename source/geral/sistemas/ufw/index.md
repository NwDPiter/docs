# UFW (Firewall)

## TL;DR

Libere o SSH **antes** de ativar o firewall:

```bash
sudo ufw allow PORTA_SSH/tcp
sudo ufw show added
sudo ufw enable
sudo ufw status numbered
```

---

## Fluxo seguro (anti-lockout)

1. Confirme a porta real do SSH:

```bash
sudo ss -lntp | grep ssh
```

2. Defina a política padrão, libere o SSH e confira as regras antes de ativar:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow PORTA_SSH/tcp
sudo ufw show added
```

3. Agende um rollback, para o caso de perder o acesso, e ative:

```bash
sudo systemd-run --on-active=5m --unit=ufw-rollback ufw disable
sudo ufw enable
```

4. **Sem fechar a sessão atual**, abra outro terminal e teste o SSH. Se conectar, cancele o rollback:

```bash
sudo systemctl stop ufw-rollback.timer
```

:::{warning}
Na nuvem, o firewall do provedor é uma camada separada: a porta precisa estar liberada nos dois.
:::

---

## Comandos rápidos

| Comando | O que faz |
|---|---|
| `sudo ufw status numbered` | Lista as regras ativas com número |
| `sudo ufw status verbose` | Mostra também as políticas padrão |
| `sudo ufw show added` | Mostra as regras adicionadas, mesmo com o UFW inativo |
| `sudo ufw allow 443/tcp` | Libera uma porta |
| `sudo ufw allow from IP_ORIGEM to any port PORTA proto tcp` | Libera uma porta só para uma origem |
| `sudo ufw deny PORTA/tcp` | Bloqueia uma porta |
| `sudo ufw insert 1 deny from IP_ORIGEM` | Bloqueia uma origem antes das demais regras |
| `sudo ufw delete NUMERO` | Remove a regra pelo número |
| `sudo ufw delete allow 443/tcp` | Remove a regra pelo conteúdo |
| `sudo ufw reload` | Recarrega as regras |
| `sudo ufw disable` | Desativa o firewall |

:::{note}
- A **primeira** regra que casa vence. Um `deny` depois de um `allow` mais amplo não tem efeito; use `insert`.
- Os números mudam a cada `delete`. Rode `status numbered` de novo antes de remover a próxima.
:::

---

## Docker ignora o UFW

:::{warning}
Portas publicadas com `-p` ou `ports:` ficam acessíveis **mesmo com `ufw deny`**. O Docker cria as próprias regras de iptables, e esse tráfego é encaminhado ao container sem passar pelas regras de entrada do UFW.
:::

:::{seealso}
**Leitura complementar (opcional):** [Comandos comuns do Docker](../../containers-e-orquestracao/docker/comandos-comuns/index) explica a publicação de portas com `-p`. Não é necessário conhecer Docker para usar as demais regras desta página.
:::

Atrás de um proxy reverso instalado no host, publique somente no loopback:

```yaml
services:
  app:
    image: IMAGEM
    ports:
      - "127.0.0.1:PORTA:PORTA"
```

```bash
docker run -d -p 127.0.0.1:PORTA:PORTA IMAGEM
```

Se o proxy também for um container, não publique a porta da aplicação: coloque os dois na mesma rede Docker.

Para conferir o que está exposto (`0.0.0.0` ou `[::]` significa todas as interfaces):

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```
