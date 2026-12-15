# Guia de instalação do Arch Linux

Um passo a passo para quem nunca instalou o Arch. Cada comando e cada pacote vem com uma explicação. No fim você terá um sistema base funcionando, em modo texto, com o essencial instalado.

**Caminho principal:** computador com UEFI, disco inteiro dedicado ao Arch (sem dual boot), sistema de arquivos ext4 e bootloader GRUB.

> **Atenção:** este guia apaga todo o conteúdo do disco escolhido. Faça backup antes de começar.

## Capítulos

1. [Preparação: ISO, pendrive e BIOS](01-preparacao.md)
2. [Teclado, internet e relógio](02-teclado-internet-relogio.md)
3. [Particionamento do disco](03-particionamento.md)
4. [Formatar e montar as partições](04-formatar-montar.md)
5. [Instalar o sistema base](05-instalar-base.md)
6. [Configurar o sistema](06-configurar-sistema.md)
7. [Bootloader (GRUB)](07-bootloader.md)
8. [Primeiro boot](08-primeiro-boot.md)
9. [Drivers de vídeo](09-drivers-video.md)
10. [Pacotes essenciais](10-pacotes-essenciais.md)
11. [AUR e yay](11-aur.md)

## Alternativas

Substituem partes do caminho principal. Leia antes de começar, se quiser usar alguma.

- [btrfs no lugar do ext4](alternativas/btrfs.md)
- [systemd-boot no lugar do GRUB](alternativas/systemd-boot.md)
- [Limine no lugar do GRUB](alternativas/limine.md)

## Extras

- [Hibernação](extras/hibernacao.md)
- [Impressoras e scanners](extras/impressoras.md)
- [Algo deu errado](extras/problemas.md)

## Como ler os comandos

- Digite cada linha e aperte Enter.
- Textos em MAIÚSCULAS, como `/dev/PARTICAO_RAIZ` ou `NOME_DA_REDE`, devem ser trocados pelos seus.
- `sudo` executa o comando como administrador. Na instalação você já é o administrador (root), então ele só aparece depois do primeiro boot.

A [ArchWiki](https://wiki.archlinux.org/title/Installation_guide) é a referência oficial. Se algo aqui divergir dela, a wiki está mais atualizada.
