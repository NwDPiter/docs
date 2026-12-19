# Reconfiguração do Limite de Upload no WordPress (Docker: Apache e FPM-Alpine + Nginx)

## 1. Visão Geral
Por padrão, as imagens oficiais do WordPress em containers limitam o envio de arquivos (mídias, temas e plugins) a **2 MB**. 

Este guia apresenta **duas abordagens** para aumentar esse limite em ambientes Docker, detalhando onde aplicar cada uma conforme a arquitetura da imagem utilizada (**Apache** ou **PHP-FPM Alpine**) e como ajustar a trava de requisição do servidor web **Nginx**.

---

## 2. Parâmetros Envolvidos
Para evitar falhas de memória ou interrupções por tempo limite (*timeout*) durante o envio de arquivos grandes, quatro diretivas do PHP devem ser ajustadas em conjunto:

* **`upload_max_filesize`**: Tamanho máximo permitido para um único arquivo enviado.
* **`post_max_size`**: Tamanho máximo total dos dados enviados na requisição (deve ser **igual ou maior** que o `upload_max_filesize`).
* **`memory_limit`**: Quantidade máxima de memória RAM que o PHP pode consumir (deve ser **maior** que o `post_max_size`).
* **`max_execution_time` / `max_input_time`**: Tempo máximo (em segundos) que o servidor aguarda o recebimento e processamento do arquivo antes de encerrar a conexão.

---

## 3. Configuração do PHP no Container (Escolha 1 Método)

Escolha entre o **Método A** (universal, recomendado para infraestrutura como código) ou o **Método B** (direto na aplicação, exclusivo para containers com Apache).

### Método A: Via Mapeamento de Volume e `uploads.ini` (Universal: Apache e FPM-Alpine)
Esta é a abordagem recomendada para produção. Ela é persistente e funciona de forma idêntica tanto na imagem `wordpress:latest` (Apache) quanto na `wordpress:fpm-alpine` (PHP-FPM).

#### Passo 1: Criar o arquivo `uploads.ini`
No servidor hospedeiro (*host*), na mesma pasta do seu `docker-compose.yml`, crie um arquivo chamado `uploads.ini` com o conteúdo abaixo (exemplo configurado para **64 MB**):

```ini
file_uploads = On
memory_limit = 256M
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 300
max_input_time = 300
```

#### Passo 2: Mapear o volume no `docker-compose.yml`
Adicione o mapeamento do arquivo `uploads.ini` no diretório de configurações adicionais do PHP dentro do container (`/usr/local/etc/php/conf.d/`):

```yaml
services:
  wordpress:
    # Compatível com 'wordpress:latest' (Apache) e 'wordpress:fpm-alpine'
    image: wordpress:fpm-alpine
    volumes:
      - wordpress_data:/var/www/html
      - ./uploads.ini:/usr/local/etc/php/conf.d/uploads.ini
```

#### Passo 3: Aplicar as alterações
Recrie o container para carregar o novo volume:

```bash
docker compose up -d
```

---

### Método B: Via Arquivo `.htaccess` (Exclusivo para Imagem Apache)
Esta abordagem não exige alterações no `docker-compose.yml` ou reinicialização do container. 

> **Atenção:** O arquivo `.htaccess` é processado **apenas pelo Apache** (`wordpress:latest` e variantes). Se você utiliza a imagem `wordpress:fpm-alpine`, o `.htaccess` será completamente ignorado e você deve utilizar o **Método A**.

#### Passo 1: Editar o arquivo `.htaccess`
Acesse o diretório raiz da instalação do WordPress (mapeado em `/var/www/html/.htaccess`) e adicione o bloco abaixo logo após a linha `# END WordPress`:

```apache
# Aumentar limite de upload
php_value upload_max_filesize 64M
php_value post_max_size 64M
php_value memory_limit 256M
php_value max_execution_time 300
php_value max_input_time 300
```

#### Passo 2: Verificar possíveis erros
* As alterações entram em vigor imediatamente sem precisar reiniciar o container.
* **Erro 500 (Internal Server Error):** Caso o site fique inacessível após salvar, significa que o servidor bloqueia a diretiva `php_value` via `.htaccess`. Remova as linhas inseridas e utilize o **Método A**.

---

## 4. Configuração Obrigatória no Nginx (Servidor Web ou Proxy Reverso)

Independentemente de você escolher o Método A ou o Método B no PHP, o **Nginx** possui uma trava própria que limita o tamanho das requisições HTTP a **1 MB** por padrão. Sem esse ajuste, o envio falhará com o erro **`413 Request Entity Too Large`** antes de chegar ao WordPress.

Isso vale tanto quando o Nginx atua como **servidor web** (pareado com `wordpress:fpm-alpine`) quanto como **proxy reverso** na frente do `wordpress:apache`.

### Onde configurar no Nginx
Localize o arquivo de configuração do Nginx (geralmente `/etc/nginx/nginx.conf` ou `/etc/nginx/conf.d/default.conf` dentro do container do Nginx) e adicione a diretiva `client_max_body_size`.

#### Opção 1: Apenas para o site específico (Recomendado)
Adicione a linha dentro do bloco `server { ... }` do seu domínio:

```nginx
server {
    listen 80;
    server_name seusite.com.br;

    # Deve ser igual ou maior que o valor configurado no PHP
    client_max_body_size 64M;

    root /var/www/html;
    index index.php;

    location ~ \.php\$ {
        fastcgi_pass wordpress:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME \(document_root\)fastcgi_script_name;
        
        # Evita timeout do Nginx em uploads grandes
        fastcgi_read_timeout 300;
    }
}
```

#### Opção 2: Globalmente para todos os sites no Nginx
Para aplicar a regra em todos os sites gerenciados por esse Nginx, insira a diretiva dentro do bloco `http { ... }` no arquivo `/etc/nginx/nginx.conf`:

```nginx
http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    # Limite global de upload
    client_max_body_size 64M;

    include /etc/nginx/conf.d/*.conf;
}
```

### Aplicando a configuração no Nginx
Após salvar o arquivo, valide a sintaxe e recarregue o serviço (substitua `nome_container_nginx` pelo nome real do container):

```bash
docker exec nome_container_nginx nginx -t
docker exec nome_container_nginx nginx -s reload
```

---

## 5. Validação do Ambiente

Para confirmar que todas as camadas (Nginx + PHP + WordPress) aplicaram o novo limite:

1. Acesse o painel administrativo do WordPress (`/wp-admin`).
2. Navegue até **Mídia** > **Adicionar novo arquivo**.
3. Verifique se a mensagem abaixo da área de upload exibe: **`Tamanho máximo de upload de arquivo: 64 MB`**.
4. Faça o envio de um arquivo maior que 10 MB para confirmar que não ocorre erro `413` (bloqueio no Nginx) nem falha de memória/tempo no PHP.
