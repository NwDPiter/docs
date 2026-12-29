# Ansible: boas práticas e padrões

## TL;DR

```bash
ansible-playbook PLAYBOOK.yml --syntax-check
ansible-playbook PLAYBOOK.yml --check --diff --limit HOST
ansible-playbook PLAYBOOK.yml --diff --limit HOST
```

- Rodar duas vezes deve terminar com `changed=0` na segunda.
- Simule e aplique em **um** host antes de aplicar em todos.
- Valide antes de qualquer tarefa destrutiva.
- Segredo só no Vault.

:::{seealso}
**Complementar (opcional):** Ansible normalmente conecta aos hosts por SSH. Se suas chaves protegidas por senha exigirem carregamento no agente, veja [SSH-agent](../../redes-e-acesso-remoto/ssh/ssh-agent/index). O agente não é obrigatório para todas as formas de autenticação.
:::

---

## Idempotência

Prefira módulos a `shell`/`command`: eles comparam o estado atual antes de alterar.

```yaml
# Evite: duplica a linha a cada execução
- name: Ajustar swappiness
  ansible.builtin.shell: echo "vm.swappiness=10" >> /etc/sysctl.conf

# Prefira
- name: Ajustar swappiness
  ansible.posix.sysctl:
    name: vm.swappiness
    value: "10"
```

Quando `command` for inevitável, informe quando ele deve rodar e o que conta como mudança:

```yaml
- name: Inicializar aplicação
  ansible.builtin.command:
    cmd: /opt/app/init.sh
    creates: /opt/app/.inicializado

- name: Consultar versão
  ansible.builtin.command: /opt/app/bin/app --version
  register: app_version
  changed_when: false
  check_mode: false
```

`check_mode: false` faz a tarefa rodar até no `--check`. Use só em tarefas de leitura.

---

## `--check --diff`

| Flag | O que faz |
|---|---|
| `--check` | Simula, sem alterar nada |
| `--diff` | Mostra as mudanças em arquivos e templates |
| `--limit HOST` | Restringe a execução a um host ou grupo |

:::{warning}
- No `--check`, tarefas com `command` e `shell` normalmente são puladas. Uma simulação limpa não garante a execução real.
- O `--diff` pode mostrar segredos na tela. Use `diff: false` ou `no_log: true` nessas tarefas.
:::

---

## Tags

```yaml
- name: Aplicar configuração do Nginx
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  tags: [nginx, config]

- name: Remover dados antigos
  ansible.builtin.file:
    path: "{{ app_data_dir }}"
    state: absent
  tags: [never, limpeza]
```

```bash
ansible-playbook PLAYBOOK.yml --list-tags
ansible-playbook PLAYBOOK.yml --tags config
ansible-playbook PLAYBOOK.yml --skip-tags nginx
```

- `never`: só roda quando pedida (`--tags limpeza`). Boa proteção para tarefas destrutivas.
- `always`: roda sempre, salvo `--skip-tags always`. Use nas validações.
- Tags em `import_tasks` são herdadas pelas tarefas internas; em `include_tasks`, valem só para o próprio include.

---

## Validação antes de tarefas destrutivas

Falhe cedo se uma variável estiver vazia ou perigosa:

```yaml
- name: Validar diretório antes de remover
  ansible.builtin.assert:
    that:
      - app_data_dir is defined
      - app_data_dir is match('^/srv/app/[^/.]+$')
    fail_msg: "app_data_dir ausente ou fora de /srv/app"
  tags: [always]
```

Valide o arquivo antes de substituir o original:

```yaml
- name: Aplicar sshd_config
  ansible.builtin.template:
    src: sshd_config.j2
    dest: /etc/ssh/sshd_config
    owner: root
    group: root
    mode: "0600"
    backup: true
    validate: /usr/sbin/sshd -t -f %s
  notify: Recarregar ssh
```

Em mudanças arriscadas, use `serial: 1` no play para atingir um host por vez.

---

## Estrutura recomendada

```text
ansible/
├── ansible.cfg
├── requirements.yml          # collections e roles externas, com versão fixada
├── inventories/
│   ├── hml/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   │       └── all/
│   │           ├── vars.yml
│   │           └── vault.yml # criptografado
│   └── prd/
├── playbooks/
│   └── site.yml
└── roles/
    └── NOME_DA_ROLE/
        ├── defaults/main.yml # variáveis que podem ser sobrescritas
        ├── tasks/main.yml
        ├── handlers/main.yml
        ├── templates/
        └── meta/main.yml
```

- Uma role por responsabilidade.
- Prefixe as variáveis com o nome da role (`nginx_port`, não `port`).
- Separe inventários por ambiente, para não aplicar em produção por engano.
- Use nomes completos de módulos (`ansible.builtin.copy`).

---

## Meus scripts e convenções

### Scripts

*Reservado: adicionar uma linha por script.*

| Script / Playbook | O que faz | Destrutivo? | Tags |
|---|---|---|---|
| `NOME_DO_SCRIPT` | A preencher | A preencher | A preencher |

### Shell

Todo script Bash começa com:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

| Opção | Efeito |
|---|---|
| `-e` | Para no primeiro erro (com exceções, como comandos dentro de `if`) |
| `-u` | Variável não definida vira erro |
| `-o pipefail` | O pipeline falha se qualquer etapa falhar |

No módulo `shell`, declare o Bash: o padrão é `/bin/sh`, que pode não aceitar `pipefail`.

```yaml
- name: Gerar dump compactado
  ansible.builtin.shell:
    cmd: |
      set -euo pipefail
      pg_dump NOME_DO_BANCO | gzip > /backup/banco.sql.gz
    executable: /bin/bash
```

### Variáveis e Vault

Em `vars.yml`, aponte para a variável do Vault. Assim dá para achar onde ela é usada sem descriptografar nada:

```yaml
db_password: "{{ vault_db_password }}"
```

```bash
ansible-vault create inventories/hml/group_vars/all/vault.yml
ansible-vault edit inventories/hml/group_vars/all/vault.yml
ansible-playbook PLAYBOOK.yml -i inventories/hml/hosts.yml --ask-vault-pass
```

- Use `no_log: true` em tarefas que manipulam segredos.
- Nunca passe segredo por `-e` na linha de comando: ele fica no histórico e na lista de processos.
- Mantenha o arquivo de senha do Vault fora do Git.
