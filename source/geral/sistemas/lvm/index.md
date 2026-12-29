# Gerenciando Volumes Lógicos (LVM)

## Pirâmide de Análise (Comandos de Inspeção)

* **`pvs` (Physical Volumes):** Lista as partições ou discos físicos inicializados para uso no LVM e mostra o espaço livre em cada um.
* **`vgs` (Volume Groups):** Exibe o tamanho total e o espaço disponível no "pool" (grupo) que soma todos os discos físicos.
* **`lvs` (Logical Volumes):** Mostra os volumes lógicos criados (as "partições virtuais") e seus tamanhos atuais. *(Nota: ele lista os volumes existentes, mesmo que não estejam montados em uma pasta).*

```{mermaid}
graph TD
    %% Camada Física
    D1[Disco/Partição 1]
    D2[Disco/Partição 2]

    %% Camada de Grupo de Volumes
    VG[Grupo de Volumes - VG]

    %% Camada Lógica
    L1["/root"]
    L2["/var"]
    L3["/home"]

    %% Conexões e Legendas da Camada Física
    D1 --> VG
    D2 --> VG
    subgraph "Camada Física (pvs)"
        D1
        D2
    end

    %% Legendas da Camada de Grupo de Volumes
    subgraph "Pool de Espaço (vgs)"
        VG
    end

    %% Conexões e Legendas da Camada Lógica
    VG --> L1
    VG --> L2
    VG --> L3
    subgraph "Camada Lógica (lvs)"
        L1
        L2
        L3
    end

    %% Estilos: caixas claras e texto preto
    style D1 fill:#e3f2fd,stroke:#1565c0,stroke-width:1px,color:#000
    style D2 fill:#e3f2fd,stroke:#1565c0,stroke-width:1px,color:#000
    style VG fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#000
    style L1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000
    style L2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000
    style L3 fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000
```

## 📋 O Fluxo Recomendado (Do Disco Físico até a Pasta)

### 0. Diagnóstico Inicial (Sempre rode antes)
Verifique qual partição física pertence ao LVM (`pvs`), o layout do disco (`lsblk`), o caminho exato no `/dev/mapper/` e o sistema de arquivos (`df -Th`):
```bash
sudo pvs && lsblk && df -Th -x tmpfs -x devtmpfs
```
Ou mais organizado

```bash
echo -e "\n=== 1. LVM (PVS) ===" && sudo pvs && echo -e "\n=== 2. DISCOS (LSBLK) ===" && lsblk && echo -e "\n=== 3. ESPAÇO (DF) ===" && df -Th -x tmpfs -x devtmpfs
```

::: {important}
**Atenção: O LVM nem sempre estará no `sda5`!**
O número da partição **não é um padrão universal** e muda conforme o tipo de boot (BIOS Legacy vs. UEFI) e a distribuição Linux:
* **Debian / Ubuntu (BIOS Legacy / MBR):** Costuma usar **`sda5`** (ou `vda5`). Como o formato MBR antigo limita o disco a 4 partições primárias, o instalador cria uma partição estendida (`sda2`) e joga o LVM para dentro dela como partição lógica (numeração a partir do 5).
* **Ubuntu Server moderno (UEFI / GPT):** Geralmente cria o LVM direto na **`sda3`** (ou `vda3`), pois a tabela GPT moderna não tem limite de 4 partições.
* **Red Hat / Rocky / AlmaLinux:** Costuma colocar o LVM na **`sda2`** ou **`sda3`**.

**Regra de ouro:** Nunca assuma o número da partição. Sempre confira a coluna **PV** na saída do comando **`sudo pvs`** antes de executar o passo 1.
:::

### 1. Mexer na partição física
Garante que o "pedaço de metal virtual" mudou de tamanho. Substitua o disco e o número pelo que você identificou no `sudo pvs` (nos exemplos abaixo usamos `sda` e `5`):

* **Método 1 — Via `growpart` (Mais recomendado / Automático):**
  ```bash
  sudo growpart /dev/sda 5
  ```
  *(Atenção ao espaço entre o nome do disco e o número da partição. Se não estiver instalado no Debian/Ubuntu, rode `sudo apt install cloud-guest-utils`).*

* **Método 2 — Via `cfdisk` (Visual / Interativo):**
  ```bash
  sudo cfdisk /dev/sda
  ```
  *Navegue com as setas até a partição LVM (ex: `sda5`), selecione **[ Resize ]**, confirme o tamanho, vá em **[ Write ]**, digite `yes` e depois **[ Quit ]**.*

::: {note}
**Comparativo de Ferramentas de Partição (`growpart` vs `cfdisk` vs `parted`):**
* **`growpart` (Ideal para VMs e Cloud):** Faz tudo em um único comando sem menus. Ele estica a partição até o fim do espaço livre, resolve partições estendidas (`sda2` + `sda5`) sozinho e já avisa o kernel da mudança.
* **`cfdisk` (Ideal para conferência visual):** Abre um menu gráfico no terminal. Ótimo para visualizar o layout do disco antes de salvar. Se houver uma partição estendida (`sda2`) envolvendo a lógica (`sda5`), você deve aumentar a `sda2` primeiro e depois a `sda5`.
* **Alternativa Clássica (`parted` + `partprobe`):** Caso esteja em um servidor restrito sem acesso a repositórios para instalar o `growpart` e não queira usar o menu do `cfdisk`, o fluxo tradicional exige 3 comandos que substituem este passo:
  1. `sudo parted /dev/sda print free` *(verifica o espaço livre)*
  2. `sudo parted /dev/sda` *(entra no console e usa `resizepart 2 100%` e `resizepart 5 100%`)*
  3. `sudo partprobe /dev/sda` *(força o kernel a reler a tabela de partições)*
:::

### 2. Avisar o LVM que o disco cresceu (Obrigatório em todos os métodos)
Logo após redimensionar a partição, rode o `pvresize` apontando para a partição identificada no `sudo pvs` *(ex: `/dev/sda5`)*:
```bash
sudo pvresize /dev/sda5
```
*Esse comando injeta os Gigabytes novos no "pool" do LVM. Você pode conferir o saldo livre rodando `sudo vgs`.*

### 3. Expandir a "gaveta" (Volume Lógico) e o Sistema de Arquivos
Use o `lvextend` com a flag **`-r`** (`--resizefs`), que é o padrão moderno recomendado. Ele estende o volume lógico e já redimensiona o sistema de arquivos (`ext4` ou `xfs`) automaticamente no mesmo comando:

```bash
sudo lvextend -r -L +30G /dev/mapper/NOME_DO_LV # Exemplo: /dev/mapper/Pdrops--vg-var
```

::: {note}
**Como fazer o Passo 3 manualmente (sem a flag `-r`):**
Caso precise executar os dois processos de forma separada:
1. Estenda apenas o Volume Lógico: `sudo lvextend -L +30G /dev/mapper/NOME_DO_LV`
2. Redimensione o sistema de arquivos manualmente:
   * Para **ext4**: `sudo resize2fs /dev/mapper/NOME_DO_LV`
   * Para **XFS**: `sudo xfs_growfs /ponto/de/montagem` *(ex: `/var`)*
:::

::: {important}
**Boa prática:** Recomendo aumentar os volumes aos poucos e deixar uma reserva livre no `vgs`. Diminuir um volume LVM depois é um processo arriscado, mas aumentar é instantâneo e seguro.
:::

---

::: {note}
**Resumo Mental (Fluxo Ouro — De fora para dentro):**
0. `sudo pvs` (Descobre qual é a partição exata do LVM) ➡️
1. `growpart` ou `cfdisk` (Aumenta a partição e avisa o kernel) ➡️
2. `pvresize` (Aumenta o Physical Volume no LVM) ➡️
3. `lvextend -r` (Aumenta o Volume Lógico + Sistema de Arquivos).
:::
