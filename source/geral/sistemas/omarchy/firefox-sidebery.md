# Proxy por Container no Firefox (Sidebery)

> Essa configuração serve independente do SO

## 1. Objetivo

Este guia descreve como configurar a extensão Sidebery no Mozilla Firefox para isolar sistemas internos e endereços específicos em containers dedicados, aplicando regras de expressões regulares (Regex) e direcionando o tráfego dessas abas automaticamente por meio de um servidor proxy (SOCKS ou HTTP).

::::{grid} 3
:::{grid-item-card} 🔍 (SOCKS — leitura opcional)
:link: ../../redes-e-acesso-remoto/ssh/socks/index
:link-type: doc
:shadow: sm
:::
::::

O SOCKS é opcional: o guia também cobre proxies HTTP/HTTPS. O túnel SSH não é pré-requisito para configurar o Sidebery.

## 2. Pré-requisitos

- Navegador: Mozilla Firefox instalado e atualizado.
- Extensão: Sidebery instalada via Firefox Add-ons.
   - [Plugin Sidebery](https://addons.mozilla.org/pt-BR/firefox/addon/sidebery/)
- Permissões de proxy: ao configurar um proxy no Sidebery pela primeira vez, o navegador solicitará permissão adicional para controlar as configurações de proxy da rede. É obrigatório aceitar.
- Conflitos: se você usa as extensões Firefox Multi-Account Containers ou FoxyProxy, desative as regras de redirecionamento automático delas para evitar conflitos no controle das abas.

## 3. Passo a passo de configuração

### Etapa 1: habilitar containers no Firefox (se necessário)

O Sidebery usa a API nativa de containers do Firefox. Caso a opção não apareça na extensão:

1. Abra o menu do Firefox (ícone `≡`) e vá em `Configurações`.
2. Na barra de pesquisa interna, digite `container`.
3. Marque a caixa `Ativar abas contêiner`.

### Etapa 2: acessar as configurações do Sidebery

1. Abra a barra lateral do Sidebery (atalho padrão: `Ctrl + E` ou clique no ícone da extensão).
2. Clique no ícone de engrenagem (`Settings`) no canto superior direito do painel (ou clique com o botão direito em uma área vazia da barra lateral e selecione `Settings`).

```{image} ../../assets/firefox-sidebery/settings.png
:alt: tela de config Sidebery
:width: 400px
:align: center
```
3. No menu lateral esquerdo da página de configurações, selecione a seção `Containers`.

```{image} ../../assets/firefox-sidebery/menu-containers.png
:alt: menu de containers
:width: 150px
:align: center
```

### Etapa 3: criar e configurar o container

1. Clique no botão `Create container` (Criar container) ou clique em um container existente para editá-lo.

```{image} ../../assets/firefox-sidebery/primeira-tela-sidebery.png
:alt: Primeira tela do Sidebery
:width: 400px
:align: center
```

2. Defina um nome (por exemplo, `Infraestrutura / NOC`), além de escolher um ícone e uma cor para facilitar a identificação visual da aba.

### Etapa 4: configurar o proxy específico do container

1. Dentro das propriedades do container criado, role até a opção `Use proxy` (Usar proxy).
2. Selecione o protocolo correspondente ao seu ambiente:
   - `HTTP / HTTPS`
   - `SOCKS4 / SOCKS5` (ideal para túneis SSH dinâmicos, como `ssh -D`)
3. Preencha os campos de conexão:
   - `Host / IP`: endereço do servidor proxy (por exemplo, `127.0.0.1` ou `proxy.empresa.local`)
   - `Port`: porta de escuta do proxy (por exemplo, `1080`, `3128` ou `8080`)
   - `(Opcional)` preencha `Username` e `Password` caso o proxy exija autenticação
   - `(Recomendado para SOCKS5)` marque `Proxy DNS` para que a resolução de nomes internos ocorra pelo túnel remoto, evitando vazamento de DNS local

```{image} ../../assets/firefox-sidebery/config-proxy.png
:alt: Primeira tela do Sidebery
:width: 400px
:align: center
```

### Etapa 5: adicionar regras de URL (Regex)

1. Ainda nas propriedades do container, localize a opção `Manager rules` -> `Include rule` e ative a chave correspondente.

::::{grid} 2
:gutter: 2

:::{grid-item}
```{image} ../../assets/firefox-sidebery/manger-rules.png
:alt: Manager rule
:align: center
```
:::

:::{grid-item}
```{image} ../../assets/firefox-sidebery/manager-rules-avoid.png
:alt: Manager rule configurado
:align: center
```
:::

::::

2. No campo de texto exibido, insira as expressões regulares, uma por linha. Toda regex no Sidebery deve começar e terminar com uma barra (`/`).

```{image} ../../assets/firefox-sidebery/manger-rules-config.png
:alt: Primeira tela do Sidebery
:width: 300px
:align: center
```

#### Exemplos de regras aplicadas

```text
/^https?:\/\/docs([.:\/]|$)/
/^https?:\/\/127\.0\.0\.1(:\d+)?(\/|$)/
```
> Pode ser o IP de uma VM além de "127.0.0.1"; basta seguir as regras do regex.

#### Detalhamento das expressões

| Expressão regular | O que captura | Exemplos de URLs atendidas |
| --- | --- | --- |
| `/^https?:\/\/docs([.:\/]|$)/` | Hosts `docs1` e `docs2` em HTTP/HTTPS, com ou sem porta e caminhos, evitando falsos positivos como `docs10` | `http://docs1:8080`, `https://docs2/app` |
| `/^https?:\/\/127\.0\.0\.1(:\d+)?(\/|$)/` | Endereço IP específico em qualquer porta numérica e qualquer diretório | `http://127.0.0.1:8080`, `https://127.0.0.1/admin` |

## 4. Validação e testes

1. Abra uma nova aba comum (fora do container) no Firefox.
2. Digite um dos endereços configurados na barra de endereços (por exemplo, `http://docs1:8080`) e pressione `Enter`.
3. Comportamento esperado:
   - O Sidebery interceptará a requisição automaticamente.
   - A aba será reaberta dentro do container configurado, exibindo a barra colorida e o ícone escolhido.
   - Todo o tráfego dessa aba passará exclusivamente pelo proxy definido na etapa 4, enquanto as outras abas continuam usando a conexão direta da máquina.

## 5. Solução de problemas comuns

- `O site abre fora do container`: verifique se a expressão regular começa e termina com `/` e se não há espaços em branco no final da linha no campo `Include URLs`.
- `Erro de “Servidor não encontrado” ao usar nomes curtos (docs1)`: se estiver usando proxy SOCKS5 (como túnel SSH), certifique-se de que a opção `Proxy DNS` esteja ativada nas configurações de proxy do container no Sidebery.
- `Páginas de login SSO quebram o fluxo`: se o sistema redirecionar para um provedor de autenticação externo que não funciona pelo proxy, adicione a URL de login no campo `Exclude URLs` (logo abaixo de `Include URLs`) usando a mesma sintaxe `/regex/`.

> Observação: a sintaxe e a lógica da regex precisam ser validadas com cuidado, pois pequenos erros de escaping podem fazer com que a regra pare de corresponder ao destino esperado.

