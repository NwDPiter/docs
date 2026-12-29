# Guia Rápido de Cronjobs (Crontab)

O `cron` é o agendador de tarefas nativo do Linux. Ele lê um arquivo chamado `crontab` (*cron table*) para saber qual comando executar e em qual momento.

## Resumo Rápido (Copiar e Colar)

### 1. Gerenciar o Crontab

```
# 1. Dê permissão de execução ao seu script
chmod +x /caminho/do/seu/script.sh

# 2. Edite o crontab do usuário atual (use 'sudo crontab -e' para root)
crontab -e

# 3. Liste e valide as tarefas ativas
crontab -l

```

### 2. Modelos de Agendamento e Logs

```
# Estrutura: [minuto] [hora] [dia_mes] [mes] [dia_semana] /caminho/comando

# Rodar todos os dias às 08:00 salvando logs (Recomendado)
0 8 * * * /caminho/script.sh >> /var/log/meu_script.log 2>&1

# Rodar a cada 15 minutos descartando todas as saídas (/dev/null)
*/15 * * * * /caminho/script.sh > /dev/null 2>&1

# Rodar uma única vez sempre que o servidor iniciar
@reboot /caminho/script.sh >> /var/log/boot_script.log 2>&1

```

## Explicação Detalhada e Dicas

### 1. Diferença entre Cron, Crontab e Cronjob

| Conceito | O que é | Exemplo prático | 
| ----- | ----- | ----- | 
| **Cron** | O serviço (*daemon*) do sistema que fica rodando continuamente verificando os horários. | `systemctl status cron` | 
| **Crontab** | A tabela/arquivo de configuração e o comando usado para listar ou editar os agendamentos. | `crontab -e` (editar) ou `crontab -l` (listar) | 
| **Cronjob** | Uma linha específica dentro do `crontab` que define quando e o que será executado. | `0 7,13,19 * * * /caminho/do/script.sh` | 

### 2. Anatomia de um Cronjob

Toda linha de agendamento segue exatamente esta estrutura de 5 campos de tempo seguidos pelo comando:

```
* * * * * /caminho/do/comando
│ │ │ │ │
│ │ │ │ └── Dia da semana (0 - 7) (Domingo = 0 ou 7)
│ │ │ └──── Mês (1 - 12)
│ │ └────── Dia do mês (1 - 31)
│ └──────── Hora (0 - 23)
└────────── Minuto (0 - 59)

```

#### Operadores essenciais

* `*` **(Asterisco):** Significa "todos" (todo minuto, toda hora, todo dia).

* `,` **(Vírgula):** Cria uma lista de valores específicos. Ex: `7,13,19` (às 7h, 13h e 19h).

* `-` **(Hífen):** Define um intervalo contínuo. Ex: `1-5` no dia da semana (segunda a sexta).

* `/` **(Barra):** Define intervalos de repetição (passo). Ex: `*/15` nos minutos (a cada 15 minutos).

### 3. Exemplos Práticos do Dia a Dia

| Expressão | Quando vai rodar | 
| ----- | ----- | 
| `0 * * * *` | De hora em hora (no minuto 0) | 
| `*/10 * * * *` | A cada 10 minutos | 
| `30 8 * * *` | Todos os dias às 08:30 | 
| `0 9 * * 1-5` | De segunda a sexta, às 09:00 | 
| `0 0 * * 0` | Todo domingo à meia-noite (00:00) | 
| `0 2 1 * *` | No dia 1º de cada mês, às 02:00 | 
| `@reboot` | Uma única vez sempre que o servidor iniciar | 

### 4. Gerenciamento de Logs

Por padrão, se um script gerar texto na tela e você não redirecionar a saída, o `cron` tenta enviar esse conteúdo por e-mail local para o usuário. Escolha uma das abordagens abaixo para controlar esse comportamento:

* **Salvar logs em arquivo (Recomendado para debug):** Redireciona a saída padrão (`>>`) e os erros (`2>&1`) para um arquivo de texto, mantendo o histórico para investigar falhas:

  ```
  0 8 * * * /caminho/script.sh >> /var/log/meu_script.log 2>&1
  
  ```

* **Descartar tudo no vazio (`/dev/null`):** Se não precisar de registro algum, envie tanto as mensagens normais quanto os erros para o dispositivo nulo do Linux:

  ```
  0 8 * * * /caminho/script.sh > /dev/null 2>&1
  
  ```

### 5. Armadilhas Comuns (Como evitar erros)

:::{warning}
O ambiente onde o `cron` roda é muito mais limitado do que o seu terminal interativo. Se o script funciona manualmente mas falha no `cron`, verifique os pontos abaixo:

* **Sempre use caminhos absolutos:** O `cron` não sabe onde estão os programas se o `PATH` não estiver definido. Em vez de escrever `docker`, `uv` ou `python3`, use `/usr/bin/docker` ou `/usr/bin/python3` (descubra o caminho rodando `which nome_do_comando` no terminal).

* **Caminhos internos no script:** Dentro do seu `.sh`, evite caminhos relativos como `./arquivo.txt`. Use `/home/usuario/projeto/arquivo.txt` ou adicione um `cd /home/usuario/projeto` no início do script.

* **Linha em branco no final:** Sempre deixe uma linha vazia (aperte `Enter`) após a última linha do seu `crontab`, caso contrário o `cron` pode ignorar a última tarefa configurada.
  :::