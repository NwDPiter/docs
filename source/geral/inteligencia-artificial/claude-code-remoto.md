# Claude Code remoto pelo celular

Este guia apresenta duas formas de acompanhar e continuar sessões do Claude Code pelo celular, mantendo o agente em execução no PC: o app oficial para Android **Claude by Anthropic** e o plugin oficial de Telegram. Também cobre a execução isolada com `ai-jail` e `ai-memory`.

## Visão geral das opções remotas

### App oficial para Android: Claude by Anthropic

O app **Claude by Anthropic** conecta-se à sessão local do Claude Code por meio do Remote Control e da infraestrutura da Anthropic. No Android, abra a aba **Code** e inicie ou continue a sessão remota. No terminal do PC, use `/rc` ou `/remote-control` para ativar o Remote Control na sessão atual.

- Requer login com uma conta de assinatura em `claude.ai`.
- A sessão é sincronizada pela nuvem da Anthropic.
- O PC inicia conexões HTTPS/WebSocket de saída; não é necessário abrir uma porta de entrada no roteador.
- O processo do Claude Code precisa continuar em execução no PC.

### Telegram Channels (bidirecional oficial)

Hooks antigos de Telegram normalmente enviavam apenas notificações unidirecionais. O plugin oficial de Channels é bidirecional: inicia um servidor MCP local usando **Bun**, permitindo conversar com o Claude Code em tempo real pelo Telegram, consultar arquivos do projeto e solicitar tarefas.

Os nomes de marketplace documentados para instalar o plugin incluem `telegram@claude-plugins-official` e `telegram@anthropic-plugin-directory`. Os comandos abaixo usam o primeiro.

## Configuração do Telegram Channels

1. No Telegram, converse com `@BotFather`, envie `/newbot` e siga as instruções para criar o bot.
2. Guarde o token fornecido pelo BotFather. Ele funciona como uma credencial: não o publique nem o inclua em arquivos versionados.
3. No terminal com Claude Code, instale e configure o plugin:

```text
/plugin install telegram@claude-plugins-official
/reload-plugins
/telegram:configure <TOKEN>
```

O comando de configuração salva o token em `~/.claude/channels/telegram/.env`. Substitua `<TOKEN>` pelo token real, sem incluir os sinais `<` e `>`.

4. Envie uma mensagem ao bot no Telegram. Ele responderá com um código de pareamento de seis caracteres.
5. Na sessão Claude Code, pareie o celular e restrinja o acesso:

```text
/telegram:access pair <CODIGO>
/telegram:access policy allowlist
```

Substitua `<CODIGO>` pelo código recebido. A política `allowlist` limita a interação às contas pareadas.

## Execução com `ai-jail` e `ai-memory`

Se `ai-memory` é o primeiro comando iniciado por `ai-jail` (por exemplo, em `ai-jail ai-memory run claude ...`), as regras em `[commands.claude]` no `~/.config/ai-jail/config.toml` podem não liberar a rede para esse processo. O executável inicial visto pelo jail é `ai-memory`, que então inicia o Claude Code. Verifique como as regras locais correspondem ao comando de entrada antes de presumir que uma permissão específica para `claude` será aplicada.

Há três maneiras de habilitar a rede:

1. **Configuração do projeto ou global:** habilite `network = true` no arquivo `.ai-jail` do projeto ou na configuração global aplicável. Na configuração global mencionada acima, a opção pode ser definida assim:

```toml
network = true
```

   Essa opção é abrangente para o jail; prefira a permissão mais restrita se não for necessária conectividade geral.

2. **Habilitação explícita na execução:** passe `--network` ao `ai-jail`:

```bash
ai-jail --network ai-memory run claude --channels plugin:telegram@claude-plugins-official
```

3. **Permissão mínima para o Telegram:** permita o host da API do Telegram:

```bash
ai-jail --allow-host api.telegram.org ai-memory run claude --channels plugin:telegram@claude-plugins-official
```

   Essa alternativa é mais restritiva. Se o Claude Code ou outros componentes da sessão também precisarem de conexões de rede, permita somente os hosts adicionais realmente necessários, conforme a configuração de `ai-jail` usada no PC.

### Pré-requisitos dentro do jail

- **Bun disponível no `PATH`:** o plugin usa Bun para executar o servidor MCP. Instale-o ou disponibilize-o no ambiente isolado, não apenas no host.
- **Configuração e credenciais montadas:** o jail precisa ter acesso ao diretório `~/.claude/channels`, incluindo `telegram/.env`. Mantenha as permissões e o tratamento desse arquivo restritos.
- **Servidor MCP carregado:** na sessão Claude Code, execute `/mcp` e confirme que o servidor do Telegram aparece conectado antes de tentar conversar pelo bot.
- **Acesso de rede adequado:** o processo precisa alcançar `api.telegram.org`; o Claude Code também pode precisar de conectividade própria, dependendo da forma como autentica e executa as tarefas.

## Continuidade e segurança

- O Telegram conversa com a sessão ativa do Claude Code no PC; não inicia uma sessão independente quando o processo local está parado.
- Rode a sessão dentro de `tmux` para que ela continue após desconexões do terminal ou do SSH:

```bash
tmux new -s claude
# Dentro do tmux, inicie ai-jail, ai-memory e Claude Code.
```

  Para voltar à sessão depois, use `tmux attach -t claude`.
- O app **Claude by Anthropic** e o Telegram Channels têm fluxos distintos: o Remote Control usa a nuvem da Anthropic; o plugin de Telegram conecta-se ao servidor MCP executado junto à sessão local.
- Considere o alcance de acesso ao projeto antes de parear o bot: mensagens autorizadas podem solicitar leitura de arquivos e execução de tarefas pelo agente.
- Evite combinar acesso remoto com `--yolo` ou `--dangerously-skip-permissions`. Essas opções reduzem ou removem confirmações de permissão; uma instrução enviada remotamente pode então causar alterações ou executar ações sem revisão local.
- Não compartilhe o token do bot, use a política `allowlist` e remova o pareamento se o acesso não for mais necessário.
