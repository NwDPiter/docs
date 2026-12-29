# Migração: Apache -> FPM-Alpine

Esta documentação descreve o procedimento passo a passo para migração do serviço WordPress da imagem padrão baseada em Apache (wordpress:latest) para a versão otimizada com PHP-FPM em Alpine Linux (wordpress:(VERSÃO)-fpm-alpine), integrada ao Nginx como proxy-reverso do ambiente.

## Visão Geral das Alterações

- Imagem Docker: Alterada de wordpress:latest para wordpress:(VERSÃO)-fpm-alpine.

- Comunicação Webserver: Transição de Reverse Proxy HTTP (proxy_pass) para FastCGI (fastcgi_pass).

- Mapeamento de Volumes: Alterado o ponto de montagem do container de /var/www/html para /var/www/projeto para isolamento de diretórios e prevenção do erro File Not Found.
---
### 1. Configuração do Docker Compose (wordpress)

A nova imagem será da tag "*(VERSÃO)-fpm-alpine*" e o caminho interno do volume será alterado para */var/www/<NOME_SITE>*:

```yml
services:
  wordpress:
    image: wordpress:(VERSÃO)-fpm-alpine
    restart: always
    volumes:
      - /var/lib/containers/<NOME_SITE>/wp_data:/var/www/<NOME_SITE>
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress_password
      WORDPRESS_DB_NAME: wordpress
    network:
        web:
            external: true
```

---

### 2. Serviço Nginx

O Nginx precisa acessar o volume do SITE diretamente para servir arquivos estáticos (.css, .js, imagens...):

```yml
services:
  nginx:
    image: nginx:alpine
    restart: always
    volumes:
      - /var/lib/containers/wordpress/wp_html:/var/www/html # Site principal
      # Mapeamento do volume de SITES adicionais
      - /var/lib/containers/<NOME_SITE>/wp_data:/var/www/<NOME_SITE>
      - /var/lib/containers/<NOME_SITE>/wp_data:/var/www/<NOME_SITE> # "Pode compartilhar quantos quiser...."
      - /var/lib/containers/webserver/nginx-conf:/etc/nginx/conf.d:ro
    network:
        web:
            external: true
```


### 3. Configuração do Nginx (default.conf)

Abaixo está o bloco de configuração atualizado para atender às requisições do WordPress via FastCGI/PHP-FPM:

```bash
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name <NOME_SITE>.<DOMAIN>;

    index index.php index.html index.htm;
    root /var/www/<NOME_SITE>;
    server_tokens off;

    ssl_certificate /etc/letsencrypt/live/<DOMAIN>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<DOMAIN>/privkey.pem;

    include /etc/nginx/conf.d/options-ssl-nginx.conf;

    # Cabeçalhos de Segurança
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src * data: 'unsafe-eval' 'unsafe-inline'" always;

    client_max_body_size 64M;

    # Suporte a Permalinks do WordPress
    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    # Encaminhamento de requisições PHP para o PHP-FPM
    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass IP:<PORTA_LIBERADA_NO_COMPOSE>;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }

    # Bloqueio de arquivos protegidos (.htaccess, .htpasswd, etc)
    location ~ /\.ht {
        deny all;
    }

    # Logs e regras para arquivos estáticos
    location = /favicon.ico {
        log_not_found off; 
        access_log off;
    }

    location = /robots.txt {
        log_not_found off; 
        access_log off; 
        allow all;
    }

    location ~* \.(css|gif|ico|jpeg|jpg|js|png)$ {
        expires max;
        log_not_found off;
    }
}
```

### 4. Passo a Passo do Procedimento

Ajuste na Configuração do Nginx (default.conf):

Substituição do bloco proxy_pass pelo try_files e tratamento FastCGI na porta 8203.

Definição da diretiva root /var/www/projeto;.

Atualização dos Volumes no docker-compose.yml:

Alteração do caminho interno no container WordPress para /var/www/projeto.

Inclusão da montagem no container do Nginx para a entrega de estáticos.

Aplicação das Mudanças:

Recriação dos containers:

docker compose down
docker compose up -d



Teste e recarregamento das configurações do Nginx:

docker exec nginx_container nginx -t
docker exec nginx_container nginx -s reload



### 5. Troubleshooting / Solução de Problemas

!!! failure "Erro: File Not Found (404/FastCGI)"
Causa: Incompatibilidade entre o caminho configurado na diretiva root do Nginx e a estrutura de pastas interna no container FPM ($document_root).

**Solução:** Padronização do caminho absoluto em ambos os containers para `/var/www/projeto`, fazendo com que o `SCRIPT_FILENAME` resolva para o caminho exato onde o arquivo `.php` se encontra no sistema de arquivos do FPM.

