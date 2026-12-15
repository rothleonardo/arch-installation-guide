# Hibernação

A suspensão acorda em segundos, mas continua gastando bateria. A hibernação grava a RAM no swap e desliga o computador: não gasta nada, mas demora mais para voltar. É opcional.

## Vale a pena?

Vale em um notebook que fica horas fora da tomada. Melhor não usar quando:

- o computador é um desktop ou fica sempre na tomada;
- o Secure Boot está ligado (o kernel costuma bloquear a hibernação);
- o disco é criptografado e o swap não (a RAM, com senhas, ficaria legível);
- há dual boot (mexer nas partições com o Linux hibernado pode corromper dados).

## Ativar

Você precisa de um swap com o tamanho indicado na [tabela](../03-particionamento.md#partição-de-swap). Neste guia (UEFI e initramfs padrão do Arch) não há mais nada a configurar.

Confira a linha usada pelo initramfs:

```bash
grep ^HOOKS /etc/mkinitcpio.conf
```

- Se ela contém `systemd`, está pronto.
- Se contém `udev`, acrescente `resume` antes de `fsck` (ou no fim) e rode `sudo mkinitcpio -P`. Depois reinicie.

## Testar

Salve o seu trabalho antes:

```bash
systemctl hibernate
```

Ligue o computador de novo: os programas devem voltar como estavam. Em alguns hardwares, Wi-Fi, vídeo ou áudio podem falhar na volta.

Depois de configurada, há também o `systemctl suspend-then-hibernate`, que suspende e, após um tempo, hiberna.
