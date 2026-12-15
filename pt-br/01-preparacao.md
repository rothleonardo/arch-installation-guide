# 1. Preparação: ISO, pendrive e BIOS

## Baixar a ISO

A ISO é a imagem do instalador. Baixe somente pela [página oficial](https://archlinux.org/download/).

## Conferir o arquivo

A página de download mostra o código SHA256 da ISO. Compare com o do arquivo baixado, para ter certeza de que ele não veio corrompido ou alterado.

No Linux:

```bash
sha256sum archlinux-*.iso
```

No Windows (PowerShell), com o nome do arquivo que você baixou:

```powershell
Get-FileHash .\NOME_DO_ARQUIVO.iso -Algorithm SHA256
```

Os dois códigos precisam ser iguais.

## Criar o pendrive bootável

Use uma destas ferramentas. O pendrive será apagado.

- [Rufus](https://rufus.ie) (Windows): se ele perguntar o modo de gravação, escolha **DD**.
- [balenaEtcher](https://etcher.balena.io) (Windows, Linux e macOS): escolha a ISO, o pendrive e grave.
- [Ventoy](https://www.ventoy.net): instale o Ventoy no pendrive e depois só copie a ISO para dentro dele.

## Configurar a BIOS

1. Entre na BIOS (UEFI). A tecla varia com o fabricante, geralmente `F2`, `Del`, `F10` ou `F12`. Pesquise pelo modelo do seu computador ou da placa-mãe.
2. **Desative o Secure Boot.** O instalador do Arch não é assinado para ele.
3. Confira se o modo de boot é **UEFI**, e não Legacy ou CSM.
4. Inicie pelo pendrive e escolha a opção do Arch Linux.

Ao terminar de carregar, aparece um terminal com o texto `root@archiso`. É nele que a instalação acontece.

## Conferir o modo UEFI

```bash
cat /sys/firmware/efi/fw_platform_size
```

O resultado esperado é `64`. Se aparecer um erro dizendo que o arquivo não existe, o computador iniciou em modo BIOS antigo, e este guia não se aplica. Volte à BIOS e ative o modo UEFI.

---

[Índice](README.md) · [Próximo →](02-teclado-internet-relogio.md)
