# CertStorageError

Esta documentação descreve o procedimento para resolver o erro de geração de certificados SSL no Certbot (`CertStorageError`), que ocorre quando tentativas anteriores incompletas ou alterações de subdomínios criam diretórios duplicados (como `<"SEU_DOMÍNIO">-0001` ou `-0002`...).

O método definitivo e mais seguro consiste em **fazer um backup seguro, limpar a estrutura corrompida e recriar o certificado do zero** de forma totalmente limpa.

---

## 📊 Fluxo do Processo

```{mermaid}
graph TD
    A[Início: Erro CertStorageError no Certbot] --> B[Parar Container do Certbot]
    B --> C[Criar Cópia de Segurança / Backup]
    C --> D[Apagar Diretórios Conflitantes -0001, -0002 e Originais]
    D --> E[Executar Certbot com Comando de Criação Limpo]
    E --> F{Sucesso na Validação?}
    F -- Não --> G[Verificar Porta 80 e Firewall]
    F -- Sim --> H[Apontar Nginx para Pasta Oficial Sem Número]
    H --> I[Executar Reload/Restart no Nginx]
    I --> J[Fim: HTTPS Ativo e Automatizado]
```

---

## 🛠️ Cenário e Estrutura de Volumes

O ambiente utiliza Docker Compose com o mapeamento de volumes estruturado da seguinte forma no host:
* **Caminho das configurações no Host:** `/var/lib/containers/certbot/certbot-etc`
* **Volume do Webroot (Desafio HTTP):** `/var/lib/containers/wordpress/wp_html`

---

## 🚀 Passo a Passo para Resolução

### Passo 1: Parar o container do Certbot
Antes de manipular os arquivos de configuração, garanta que o container não esteja executando nenhuma tarefa em segundo plano.
```bash
docker compose stop certbot
```

### Passo 2: Criar cópia de segurança (Backup) dos dados atuais
Nunca delete dados de classificação sem antes gerar um backup. Vamos criar uma cópia compactada da pasta atual no diretório `/tmp`.
```bash
sudo tar -czvf /tmp/certbot-etc-backup.tar.gz /var/lib/containers/certbot/certbot-etc
```

### Passo 3: Remover os diretórios conflitantes e originais
Para impedir que o Certbot continue gerando sequências numéricas (`-0003`, `-0004`), remova por completo qualquer resquício do domínio nas pastas `live`, `archive` e `renewal`:
```bash
sudo rm -rf /var/lib/containers/certbot/certbot-etc/live/<"SEU_DOMÍNIO">*
sudo rm -rf /var/lib/containers/certbot/certbot-etc/archive/<"SEU_DOMÍNIO">*
sudo rm -rf /var/lib/containers/certbot/certbot-etc/renewal/<"SEU_DOMÍNIO">*
```

### Passo 4: Executar o Certbot para geração limpa do zero
Como a pasta `renewal` foi limpa, não utilize o comando `renew`. Use o comando de criação original (`certonly`) especificando todos os domínios necessários. O Certbot criará a pasta definitiva `<"SEU_DOMÍNIO">` sem numerações:

```bash
docker compose run --rm certbot certonly --webroot \
  -w /var/www/html \
  -d <"SEU_DOMÍNIO"> \
  -d teste.<"SEU_DOMÍNIO"> \
  -d superteste.<"SEU_DOMÍNIO">
```

### Passo 5: Configurar e reiniciar o Nginx
Com o certificado gerado na pasta limpa, configure o arquivo de hosts do seu Nginx (`nginx.conf` ou correspondente) para ler o caminho padrão definitivo. **Você nunca mais precisará alterar este caminho.**

```nginx
server {
    listen 443 ssl;
    server_name <"SEU_DOMÍNIO"> integrar.<"SEU_DOMÍNIO"> orientamais.<"SEU_DOMÍNIO">;

    # Oculta a versão do Nginx por motivos de segurança
    server_tokens off;

    # Caminhos definitivos baseados em links simbólicos relativos do Certbot
    ssl_certificate /etc/letsencrypt/live/<"SEU_DOMÍNIO">/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<"SEU_DOMÍNIO">/privkey.pem;

    # Resto da sua configuração...
}
```

Aplique as alterações reiniciando o container do servidor web para atualizar a memória RAM:
```bash
docker compose restart webserver
```

---

## 🧠 Por que este método é recomendado?

1. **Automação Preservada:** O Certbot mapeia internamente os arquivos usando caminhos relativos (`../../archive/...`). Ao reconstruir do zero, ele refaz esses links perfeitamente.
2. **Renovação Transparente:** Nas próximas renovações automáticas através do comando `certbot renew`, o Certbot apenas incrementará os arquivos dentro da pasta `archive/<"SEU_DOMÍNIO">/` e atualizará os atalhos automaticamente. O Nginx continuará lendo o mesmo caminho sem intervenção manual.
3. **Consistência:** Elimina o risco de o servidor web ler chaves antigas, inválidas ou revogadas armazenadas em diretórios órfãos.
