# Configuração do Zsh no Omarchy

## 1. Resultado final

A configuração foi feita para manter o Bash como shell de login do
Omarchy e utilizar o Zsh como shell interativo.

| Componente | Situação |
| --- | --- |
| `omarchy-zsh` | Instalado |
| `zsh` | Instalado |
| `zsh-autosuggestions` | Instalado |
| `zsh-syntax-highlighting` | Instalado e carregado pela configuração do Omarchy |
| `tmux` | Configurado para iniciar novos painéis e janelas com Zsh |
| Bash como shell de login | Preservado |
| Conflito com o comando `try` | Corrigido manualmente |

Não foi instalado Oh My Zsh, Prezto ou outro framework de plugins.

## 2. Instalação do Zsh integrado ao Omarchy

O Zsh não estava instalado inicialmente. Em vez de instalar e configurar
tudo manualmente, foi utilizado o pacote de integração do Omarchy:

```bash
omarchy pkg add omarchy-zsh
```

Em seguida, foi executado o assistente:

```bash
omarchy-setup-zsh
```

O assistente configura a inicialização do Zsh no ambiente do Omarchy. O
Bash continua sendo o shell de login.

**Importante:** não executar `chsh -s /usr/bin/zsh`. A configuração
adotada mantém o Bash como shell de login e deixa o Zsh ser iniciado
pelo mecanismo do Omarchy.



Antes de alterar as configurações, foi recomendado fazer backup:

``` bash
cp ~/.bashrc ~/.bashrc.backup
```

Se já existir um arquivo Zsh, também é possível preservá-lo antes de
executar o assistente:

``` bash
[ -f ~/.zshrc ] && cp ~/.zshrc ~/.zshrc.backup
```

## 3. Pacotes instalados

A instalação foi conferida com:

``` bash
pacman -Q omarchy-zsh zsh zsh-syntax-highlighting
```

Resultado observado:

``` text
omarchy-zsh 1.5.0-2
zsh 5.9.2-1
zsh-syntax-highlighting 0.8.0-2
```

O plugin de sugestões foi instalado separadamente:

``` bash
omarchy pkg add zsh-autosuggestions
```

Resultado observado:

``` text
zsh-autosuggestions 0.7.1-1
```

### Função de cada componente

-   **`zsh-autosuggestions`:** sugere comandos com base no histórico. A
    sugestão normalmente aparece em texto esmaecido e pode ser aceita
    com a tecla de seta para a direita, conforme os atalhos do terminal.
-   **`zsh-syntax-highlighting`:** colore os comandos enquanto são
    digitados, ajudando a distinguir comandos reconhecidos de comandos
    inválidos.
-   **`omarchy-zsh`:** integra o Zsh às configurações compartilhadas do
    Omarchy. Ele também inclui outras integrações e dependências; não é
    apenas um instalador dos dois plugins desejados.

## 4. Configuração do `~/.zshrc`

O arquivo `~/.zshrc` encontrado após executar `omarchy-setup-zsh` tinha
esta estrutura:

``` zsh
# If not running interactively, don't do anything
[[ $- != *i* ]] && return

# Load zsh options, keybindings, and completion
[[ -f /usr/share/omarchy-zsh/shell/zoptions ]] && source /usr/share/omarchy-zsh/shell/zoptions

# Load shared shell configuration (aliases, functions, environment, tool init)
[[ -f /usr/share/omarchy-zsh/shell/all ]] && source /usr/share/omarchy-zsh/shell/all

# Add your own customizations below
```

Foi adicionado o carregamento do `zsh-autosuggestions` depois das
configurações compartilhadas:

``` zsh
# Autosuggestions: sugere comandos com base no histórico
source /usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh
```

O trecho final relevante do arquivo fica assim:

``` zsh
# If not running interactively, don't do anything
[[ $- != *i* ]] && return

# Load zsh options, keybindings, and completion
[[ -f /usr/share/omarchy-zsh/shell/zoptions ]] && source /usr/share/omarchy-zsh/shell/zoptions

# Load shared shell configuration (aliases, functions, environment, tool init)
[[ -f /usr/share/omarchy-zsh/shell/all ]] && source /usr/share/omarchy-zsh/shell/all

# Autosuggestions
source /usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh
```

### Por que não adicionamos novamente o syntax highlighting?

Foi executada a verificação:

``` bash
grep -Rni "zsh-syntax-highlighting" /usr/share/omarchy-zsh/
```

Ela mostrou que o plugin já é carregado por:

``` text
/usr/share/omarchy-zsh/shell/zoptions
```

Trecho encontrado:

``` zsh
[[ -f /usr/share/zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh ]] && \
  source /usr/share/zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```

Portanto, não foi necessário adicionar outra linha para o
`zsh-syntax-highlighting`. Isso evita carregá-lo duas vezes.

O pacote `zsh-autosuggestions` disponibilizou estes arquivos:

``` text
/usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.plugin.zsh
/usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh
```

Foi utilizado o segundo caminho no `.zshrc`.

### Recarregar as configurações

Para aplicar alterações no arquivo:

``` bash
source ~/.zshrc
```

## 5. Corrigir o seletor que aparecia ao executar `source ~/.zshrc`

### Sintoma

Ao executar:

``` bash
source ~/.zshrc
```

aparecia um seletor interativo de diretórios relacionado ao comando
`try`.

### Diagnóstico

Foi executado:

``` bash
type -a try
```

Resultado:

``` text
try is a shell function from /usr/share/omarchy-zsh/shell/inits
try is /usr/bin/try
```

Também foi feita a busca:

``` bash
grep -Rni "try init" ~/.zshrc ~/.bashrc /usr/share/omarchy-zsh/
```

Foi encontrado:

``` text
/usr/share/omarchy-zsh/shell/inits:22:
  eval "$(try init ~/Work/tries)"
```

A função `try` definida pelo ambiente do Omarchy podia interceptar a
chamada que deveria executar o binário externo `/usr/bin/try`.

### Correção aplicada

Antes da alteração, foi feito backup do arquivo:

``` bash
sudo cp /usr/share/omarchy-zsh/shell/inits \
  /usr/share/omarchy-zsh/shell/inits.backup
```

O arquivo foi aberto:

``` bash
sudo nvim /usr/share/omarchy-zsh/shell/inits
```

A linha original:

``` zsh
eval "$(try init ~/Work/tries)"
```

foi substituída por:

``` zsh
eval "$(SHELL=/bin/zsh command try init ~/Work/tries)"
```

**Resultado:** depois da alteração, `source ~/.zshrc` voltou a funcionar
sem abrir o seletor.

### Atenção em futuras atualizações

O arquivo alterado está em `/usr/share/omarchy-zsh/`, ou seja, pertence
ao pacote. Uma atualização de `omarchy-zsh` pode sobrescrever a
modificação manual.

Depois de atualizar o pacote, confira:

``` bash
grep -n "try init" /usr/share/omarchy-zsh/shell/inits
```

A linha corrigida esperada é:

``` zsh
eval "$(SHELL=/bin/zsh command try init ~/Work/tries)"
```

Se a alteração desaparecer, será necessário reaplicá-la ou verificar se
uma versão mais recente do pacote já contém a correção.

**Observação sobre a correção upstream:** foi identificado um PR do
Omarchy relacionado ao conflito de nome `try` na inicialização Bash. A
adaptação acima foi aplicada ao arquivo do `omarchy-zsh` para o ambiente
Zsh. Não se deve presumir que uma correção no Omarchy principal já
esteja presente em todas as versões do pacote `omarchy-zsh`.

## 6. Configurar o tmux para iniciar o Zsh

### Sintoma

Fora do tmux, o terminal já iniciava o Zsh, mas dentro do tmux o shell
continuava sendo Bash.

Foi verificado que o arquivo de configuração utilizado era:

``` text
~/.config/tmux/tmux.conf
```

A busca inicial:

``` bash
grep -nE 'default-shell|default-command|new-session|shell' ~/.config/tmux/tmux.conf
```

não encontrou configuração explícita de shell. Havia apenas uma
configuração de criação de sessão:

``` text
bind -N "Create session" C new-session -c "#{pane_current_path}"
```

### Configuração aplicada

Foi adicionada ao final de `~/.config/tmux/tmux.conf`:

``` tmux
# Use Zsh as the default shell for new tmux panes and windows
set-option -g default-shell /usr/bin/zsh
```

**Importante:** foi tentado inicialmente `set-option -s`, mas o tmux
retornou `no current session`. A configuração correta aplicada foi
`set-option -g`.

### Recarregar a configuração

Dentro de uma sessão tmux:

``` bash
tmux source-file ~/.config/tmux/tmux.conf
```

Verificar:

``` bash
tmux show-options -g default-shell
```

Resultado esperado:

``` text
default-shell /usr/bin/zsh
```

### Testar em uma nova janela

Pressione `Ctrl+B` e depois `C` para criar uma nova janela. Em seguida:

``` bash
echo $ZSH_VERSION
echo $0
```

Se `$ZSH_VERSION` mostrar uma versão, a nova janela está usando Zsh.

**Observação:** janelas e painéis que já estavam abertos continuam com o
shell antigo. A configuração vale para novos processos de shell.

Não foi necessário configurar `default-command` nem alterar o shell de
login do sistema.

## 7. Atalhos de teclado com Ctrl + setas

Foi relatado que `Ctrl + ←` e `Ctrl + →` exibiam sequências ou
caracteres estranhos, em vez de navegar entre palavras.

Foi proposta esta configuração adicional no `~/.zshrc`:

``` zsh
# Navegação com Ctrl + setas
bindkey '^[[1;5D' backward-word
bindkey '^[[1;5C' forward-word

# Início e fim da linha
bindkey '^[[H' beginning-of-line
bindkey '^[[F' end-of-line
```

Antes de adicionar ou manter esses atalhos, é importante confirmar quais
sequências o terminal e o tmux realmente enviam. Os códigos variam
conforme o terminal, o modo de teclado e a configuração do tmux.

Para inspecionar os bindings atuais:

``` bash
bindkey '^[[1;5D'
bindkey '^[[1;5C'
```

Não considerar essa parte concluída até testar os atalhos tanto fora
quanto dentro do tmux.

## 8. Verificações úteis

### Versão do Zsh

``` bash
zsh --version
```

### Pacotes instalados

``` bash
pacman -Q omarchy-zsh zsh zsh-autosuggestions zsh-syntax-highlighting
```

### Shell da sessão atual

``` bash
echo "$0"
echo "$ZSH_VERSION"
echo "$SHELL"
```

É possível que `$SHELL` continue mostrando `/usr/bin/bash`, porque ele
representa o shell de login configurado para o usuário. Isso não impede
que a sessão interativa atual esteja rodando Zsh.

### Localizar o carregamento do syntax highlighting

``` bash
grep -Rni "zsh-syntax-highlighting" /usr/share/omarchy-zsh/
```

### Localizar o carregamento do autosuggestions

``` bash
grep -n "zsh-autosuggestions" ~/.zshrc
```

### Verificar o shell padrão do tmux

``` bash
tmux show-options -g default-shell
```

### Verificar a correção do `try`

``` bash
grep -n "try init" /usr/share/omarchy-zsh/shell/inits
```

## 9. Cuidados de manutenção

1.  Manter o Bash como shell de login do Omarchy; não executar `chsh`
    para trocar para Zsh.
2.  Não adicionar novamente o `zsh-syntax-highlighting` ao `.zshrc`,
    pois ele já é carregado por `omarchy-zsh`.
3.  Manter o `zsh-autosuggestions` carregado depois das configurações
    compartilhadas do Omarchy.
4.  Após atualizar `omarchy-zsh`, conferir se a correção manual do `try`
    continua presente.
5.  Antes de modificar arquivos em `/usr/share/omarchy-zsh/`, fazer
    backup.
6.  Se os atalhos de teclado apresentarem problemas, identificar
    primeiro as sequências enviadas pelo terminal e pelo tmux, em vez de
    adicionar bindings aleatórios.

------------------------------------------------------------------------

## 10. Estrutura final das configurações

### `~/.zshrc`

Contém os carregamentos do Omarchy e o plugin adicional de sugestões:

``` zsh
# Se o shell não estiver rodando em modo interativo (ex: execução de scripts em background), encerra o carregamento imediatamente
[[ $- != *i* ]] && return

# Carrega as opções base do Zsh, atalhos padrão e o sistema de autocompletar do Omarchy
[[ -f /usr/share/omarchy-zsh/shell/zoptions ]] && source /usr/share/omarchy-zsh/shell/zoptions

# Carrega as configurações compartilhadas do ambiente (aliases, funções utilitárias, variáveis e inicialização de ferramentas)
[[ -f /usr/share/omarchy-zsh/shell/all ]] && source /usr/share/omarchy-zsh/shell/all

# Ativa o plugin de sugestões automáticas em tempo real baseadas no histórico de comandos
source /usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh

# ==========================================
# PERSONALIZAÇÕES DE ATALHOS (KEYBINDINGS)
# ==========================================

# Permite saltar palavras inteiras no terminal usando Ctrl + Seta Esquerda/Direita
bindkey '^[[1;5D' backward-word
bindkey '^[[1;5C' forward-word

# Faz as teclas Home e End levarem o cursor exatamente para o início e o fim da linha de comando
bindkey '^[[H' beginning-of-line
bindkey '^[[F' end-of-line

# Corrige o comportamento da tecla Delete para apagar o caractere à frente do cursor (em vez de inserir '~')
bindkey '^[[3~' delete-char

# ==========================================
# ALIASES E FUNÇÕES PERSONALIZADAS
# ==========================================

# Atalho rápido para abrir a interface TUI de gerenciamento de containers Docker
alias lz='lazydocker'

# Função inteligente 'take':
# - Se receber uma URL Git (http/https), clona o repositório e entra automaticamente na pasta criada
# - Se receber um caminho/nome local, cria toda a estrutura de diretórios (mkdir -p) e já acessa a pasta
take() {
  if [[ $1 =~ ^https?:// ]]; then
    git clone "$1" && cd "$(basename "${1%.git}")"
  else
    mkdir -p "$1" && cd "$1"
  fi
}
```

### `~/.config/tmux/tmux.conf`

Contém a configuração:

``` tmux
set-option -g default-shell /usr/bin/zsh
```

### `/usr/share/omarchy-zsh/shell/inits`

Contém a correção manual:

``` zsh
eval "$(SHELL=/bin/zsh command try init ~/Work/tries)"
```

------------------------------------------------------------------------

**Estado geral:** Zsh instalado e integrado ao Omarchy; os dois plugins
desejados instalados; tmux configurado para novas janelas e painéis
usarem Zsh; conflito do `try` corrigido manualmente. A configuração dos
atalhos Ctrl + setas ainda deve ser validada no terminal e no tmux.
