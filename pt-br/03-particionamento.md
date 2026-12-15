# 3. Particionamento do disco

Particionar é dividir o disco em partes com funções diferentes. Vamos criar três:

| Partição | Tamanho | Para que serve |
|---|---|---|
| EFI | 1 GB | guarda o bootloader e, neste guia, o kernel |
| swap | veja a tabela abaixo | memória extra no disco |
| raiz (`/`) | o restante | o sistema e os seus arquivos |

## Identificar o disco

```bash
lsblk
```

O comando lista os discos e partições. Discos NVMe aparecem como `nvme0n1`, e discos SATA como `sda`. O pendrive do instalador também aparece na lista: reconheça o seu disco pelo tamanho.

> **Atenção:** a partir daqui, tudo que está no disco escolhido será apagado. Confira o nome duas vezes.

## Abrir o fdisk

```bash
fdisk /dev/NOME_DO_DISCO
```

Por exemplo, `fdisk /dev/nvme0n1`. Use o nome do disco inteiro, não o de uma partição (`nvme0n1p1`). Nada é gravado até você digitar `w`. Para desistir, digite `q`.

## Criar uma tabela de partições nova

Digite:

```text
g
```

O `g` cria uma tabela GPT vazia, o formato usado com UEFI, e descarta as partições antigas. Não é preciso apagá-las uma a uma.

## Partição EFI

```text
n                  nova partição
(Enter)            número 1
(Enter)            primeiro setor padrão
+1G                tamanho
t                  mudar o tipo
uefi               tipo "EFI System"
```

Se o `fdisk` avisar que existe uma assinatura antiga (por exemplo, `vfat`) e perguntar se deve removê-la, responda `y`.

## Partição de swap

O swap recebe dados quando a RAM enche. Ele também é necessário para hibernar. Sugestão de tamanho:

| RAM | Sem hibernação | Com hibernação |
|---|---|---|
| Até 2 GB | 2x a RAM | 3x a RAM |
| 2 a 8 GB | igual à RAM | 2x a RAM |
| 8 a 64 GB | 4 a 8 GB | 1x a 1,5x a RAM |
| Mais de 64 GB | 4 a 8 GB | hibernação não recomendada |

Para ver quanta RAM você tem, saia com `q` antes de continuar e rode `free -h`.

```text
n
(Enter)            número 2
(Enter)            primeiro setor padrão
+8G                troque pelo seu tamanho
t
2                  partição 2
swap               tipo "Linux swap"
```

## Partição raiz

```text
n
(Enter)            número 3
(Enter)            primeiro setor padrão
(Enter)            usa todo o espaço restante
t
3                  partição 3
23                 tipo "Linux root (x86-64)"
```

## Conferir e gravar

```text
p                  mostra o resultado
w                  grava no disco e sai
```

---

[← Anterior](02-teclado-internet-relogio.md) · [Índice](README.md) · [Próximo →](04-formatar-montar.md)
