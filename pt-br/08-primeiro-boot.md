# 8. Primeiro boot

Faça login com o usuário que você criou. A partir de agora, comandos de administrador usam `sudo`.

## Internet

Por cabo, já deve funcionar. No Wi-Fi:

```bash
nmcli device wifi list
nmcli --ask device wifi connect "NOME_DA_REDE"
```

O `--ask` pede a senha sem que ela fique no histórico do terminal. Se preferir uma tela com menus, use `nmtui`.

Teste com `ping -c 3 archlinux.org`.

## Sincronizar o relógio

```bash
sudo timedatectl set-ntp true
```

## Ativar o multilib

O repositório `multilib` traz os programas e bibliotecas de 32 bits, usados por jogos e pela Steam.

```bash
sudo nano /etc/pacman.conf
```

Apague o `#` das **duas** linhas:

```text
[multilib]
Include = /etc/pacman.d/mirrorlist
```

## Atualizar o sistema

```bash
sudo pacman -Syu
```

`-S` instala, `y` atualiza a lista de pacotes e `u` atualiza o que está instalado.

No Arch, atualize sempre o sistema inteiro. Instalar um pacote depois de só `pacman -Sy` pode quebrar o sistema. Antes de atualizar, vale ler as [notícias do Arch](https://archlinux.org/news/).

---

[← Anterior](07-bootloader.md) · [Índice](README.md) · [Próximo →](09-drivers-video.md)
