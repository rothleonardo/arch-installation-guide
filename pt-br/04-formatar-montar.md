# 4. Formatar e montar as partições

## Identificar as partições

```bash
lsblk
```

Em um disco NVMe, elas se chamam `nvme0n1p1`, `nvme0n1p2` e `nvme0n1p3`. Em um SATA, `sda1`, `sda2` e `sda3`. Neste guia:

| Nome usado aqui | Partição |
|---|---|
| `/dev/PARTICAO_EFI` | a primeira, de 1 GB |
| `/dev/PARTICAO_SWAP` | a segunda |
| `/dev/PARTICAO_RAIZ` | a terceira |

## Formatar

Formatar cria o sistema de arquivos dentro da partição.

EFI, em FAT32 (o `-F` é maiúsculo):

```bash
mkfs.fat -F 32 /dev/PARTICAO_EFI
```

Swap:

```bash
mkswap /dev/PARTICAO_SWAP
```

Raiz, em ext4:

```bash
mkfs.ext4 /dev/PARTICAO_RAIZ
```

> Quer btrfs? Siga [btrfs no lugar do ext4](alternativas/btrfs.md) para a raiz e a montagem.

## Montar

Montar é ligar uma partição a uma pasta, para poder usá-la. O sistema novo será montado em `/mnt`.

**A ordem importa: a raiz vem primeiro.** Se a EFI for montada antes, a raiz cobre a pasta dela e a instalação fica incompleta.

```bash
mount /dev/PARTICAO_RAIZ /mnt
mount --mkdir /dev/PARTICAO_EFI /mnt/boot
swapon /dev/PARTICAO_SWAP
```

- A primeira linha monta a raiz.
- A segunda cria a pasta `/mnt/boot` e monta a EFI nela.
- A terceira ativa o swap.

Confira com `lsblk`: a coluna `MOUNTPOINTS` deve mostrar `/mnt`, `/mnt/boot` e `[SWAP]`.

---

[← Anterior](03-particionamento.md) · [Índice](README.md) · [Próximo →](05-instalar-base.md)
