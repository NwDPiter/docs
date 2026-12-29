# Comandos comuns do Docker

## TL;DR

```bash
docker ps -a                         # o que existe
docker logs -f --tail 100 CONTAINER  # o que está acontecendo
docker exec -it CONTAINER sh         # entrar no container
docker system df                     # quanto espaço está em uso
```

---

## Ciclo de vida

```bash
# Criar e iniciar
docker run -d --name CONTAINER -p 127.0.0.1:PORTA_HOST:PORTA_CONTAINER -v VOLUME:/CAMINHO_NO_CONTAINER IMAGEM

# Descartável: removido ao sair
docker run --rm -it IMAGEM sh

# Listar: em execução / todos
docker ps
docker ps -a

# Parar, iniciar, reiniciar
docker stop CONTAINER
docker start CONTAINER
docker restart CONTAINER

# Remover (precisa estar parado)
docker rm CONTAINER
```

`docker container ls` é o mesmo que `docker ps`.

:::{note}
`docker run` sempre cria um container **novo**. Para religar um que já existe, use `docker start`.
:::

---

## Inspeção e debug

```bash
# Logs em tempo real
docker logs -f --tail 100 CONTAINER
docker logs --since 10m CONTAINER

# Shell dentro do container (use bash se a imagem tiver)
docker exec -it CONTAINER sh

# Configuração completa em JSON
docker inspect CONTAINER

# Só o que interessa
docker inspect -f '{{.State.Status}} (exit {{.State.ExitCode}})' CONTAINER
docker inspect -f '{{range .Mounts}}{{.Type}} {{.Name}} {{.Source}} -> {{.Destination}}{{println}}{{end}}' CONTAINER

# CPU e memória
docker stats --no-stream
```

:::{tip}
O container morre logo ao iniciar? O `exec` não funciona nele; veja `docker logs CONTAINER` e o exit code no `inspect`.
:::

---

## Backup e transferência

Levar uma imagem para outra máquina sem registry:

```bash
# Origem
docker save -o imagem.tar IMAGEM:TAG
scp -P PORTA_SSH imagem.tar USUARIO@IP_DA_VM:/CAMINHO_DESTINO

# Destino
docker load -i /CAMINHO_DESTINO/imagem.tar
```

:::{warning}
`docker save` exporta só a **imagem**. Os dados dos volumes não vão junto.
:::

Backup de um volume (pare antes o container que escreve nele):

```bash
docker run --rm -v VOLUME:/dados:ro -v "$PWD":/backup alpine tar czf /backup/VOLUME.tar.gz -C /dados .
```

Para bancos de dados, prefira o dump da própria ferramenta (`pg_dump`, `mysqldump`).

---

## Limpeza segura

Olhe antes de apagar:

```bash
docker system df -v
docker volume ls
docker volume ls -f dangling=true

# Quem usa este volume?
docker ps -a --filter volume=VOLUME
```

| Tipo | Como surge | Como aparece no `volume ls` |
|---|---|---|
| **Nomeado** | `-v VOLUME:/CAMINHO` ou `volumes:` no Compose | Com o nome definido |
| **Anônimo** | `-v /CAMINHO` ou `VOLUME` no Dockerfile | Hash longo |

Do menos ao mais destrutivo:

| Comando | O que remove |
|---|---|
| `docker container prune` | Containers parados |
| `docker image prune` | Imagens sem tag e sem uso |
| `docker image prune -a` | Todas as imagens sem container associado |
| `docker system prune` | Containers parados, redes sem uso, imagens sem tag e cache de build; **não** toca em volumes |
| `docker volume prune` | Volumes **anônimos** sem uso |
| `docker volume prune -a` | Todos os volumes sem uso, **inclusive nomeados** |

:::{warning}
- "Sem uso" significa sem nenhum container associado. Após um `docker rm` ou `docker compose down`, o volume do seu banco conta como sem uso.
- Antes do Docker 23, `docker volume prune` **sem** `-a` já apagava volumes nomeados. Confira com `docker version`.
- `docker compose down -v` também apaga os volumes nomeados do projeto.
- Volume anônimo também pode ter dados importantes. Confira antes e faça backup.
:::
