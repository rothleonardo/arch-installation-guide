# 10. Pacotes essenciais

Os grupos abaixo cobrem o dia a dia. Instale os que fizerem sentido para você.

## Desenvolvimento

```bash
sudo pacman -S --needed git base-devel cmake python
```

- `git`: controle de versão.
- `base-devel`: compilador de C (`gcc`) e ferramentas para montar pacotes.
- `cmake`: gera os arquivos de compilação de projetos C e C++.
- `python`: interpretador Python.

## Terminal

```bash
sudo pacman -S --needed bash-completion nano vim neovim less man-db man-pages kitty
```

- `bash-completion`: completa comandos e opções com Tab.
- `nano`: editor de texto simples.
- `vim` e `neovim`: editores de texto e código, controlados pelo teclado.
- `less`: lê textos longos página por página.
- `man-db`: o comando `man`, que abre os manuais.
- `man-pages`: manuais do Linux e das funções de C.
- `kitty`: terminal gráfico. Só abre depois de você instalar um ambiente gráfico.

## Rede e transferência

```bash
sudo pacman -S --needed networkmanager wget curl openssh reflector
```

- `networkmanager`: gerencia Wi-Fi e cabo.
- `wget`: baixa arquivos pelo terminal.
- `curl`: faz requisições e downloads.
- `openssh`: acesso remoto entre computadores por SSH.
- `reflector`: escolhe os espelhos mais rápidos.

## Arquivos e discos

```bash
sudo pacman -S --needed zip unzip 7zip unrar fuse2 ntfs-3g exfatprogs dosfstools xdg-user-dirs
xdg-user-dirs-update
```

- `zip` e `unzip`: criam e extraem arquivos `.zip`.
- `7zip`: abre e cria `.7z` e outros formatos.
- `unrar`: extrai arquivos `.rar`.
- `fuse2`: necessário para rodar AppImages.
- `ntfs-3g`: ferramentas para discos NTFS, do Windows.
- `exfatprogs`: formata e repara exFAT, comum em pendrives e cartões SD.
- `dosfstools`: formata e repara FAT32.
- `xdg-user-dirs`: cria as pastas Downloads, Documentos, Imagens etc.

## Sistema e segurança

```bash
sudo pacman -S --needed btop pacman-contrib ufw
```

- `btop`: monitor de CPU, memória, disco e processos.
- `pacman-contrib`: ferramentas extras, como `paccache` (limpa o cache) e `checkupdates`.
- `ufw`: firewall simples.

## Bluetooth

```bash
sudo pacman -S --needed bluez bluez-utils
```

- `bluez`: o suporte a Bluetooth.
- `bluez-utils`: o `bluetoothctl`, para parear pelo terminal.

## Áudio

```bash
sudo pacman -S --needed pipewire pipewire-pulse pipewire-alsa wireplumber
```

- `pipewire`: servidor de áudio e vídeo.
- `pipewire-pulse`: faz programas feitos para PulseAudio funcionarem.
- `pipewire-alsa`: faz o mesmo para programas que usam ALSA.
- `wireplumber`: decide para qual dispositivo cada som vai.

## Fontes

```bash
sudo pacman -S --needed noto-fonts noto-fonts-cjk noto-fonts-emoji ttf-liberation otf-font-awesome ttf-jetbrains-mono ttf-jetbrains-mono-nerd
```

- `noto-fonts`: a maioria dos alfabetos.
- `noto-fonts-cjk`: chinês, japonês e coreano.
- `noto-fonts-emoji`: emojis.
- `ttf-liberation`: substitutas de Arial, Times New Roman e Courier New.
- `otf-font-awesome`: ícones.
- `ttf-jetbrains-mono`: fonte para código.
- `ttf-jetbrains-mono-nerd`: a mesma fonte, com ícones para o terminal.

## Notebook: brilho e energia

```bash
sudo pacman -S --needed brightnessctl power-profiles-daemon python-gobject upower
```

- `brightnessctl`: ajusta o brilho da tela.
- `power-profiles-daemon`: alterna entre economia, equilibrado e desempenho (desempenho só em hardware compatível).
- `python-gobject`: necessário para o comando `powerprofilesctl`.
- `upower`: informa o nível e o estado da bateria.

Opcional: `ddcutil` ajusta o brilho de monitores externos.

## Ativar os serviços

Rode só as linhas do que você instalou.

```bash
sudo systemctl enable --now bluetooth            # Bluetooth
sudo systemctl enable --now power-profiles-daemon # perfis de energia
sudo systemctl enable --now paccache.timer       # limpa o cache de pacotes toda semana
sudo systemctl enable --now fstrim.timer         # manutenção do SSD
sudo systemctl enable --now reflector.timer      # atualiza os espelhos toda semana
```

Para o `reflector` automático usar o seu país, acrescente `--country Brazil` em `/etc/xdg/reflector/reflector.conf`.

Firewall:

```bash
sudo ufw default deny incoming
sudo systemctl enable --now ufw
sudo ufw enable
```

A primeira linha bloqueia conexões vindas de fora. As outras ligam o firewall agora e em todo boot.

O áudio (PipeWire) inicia sozinho no próximo login. O `sshd` fica desligado: só ative se for acessar este computador de outro, com `sudo ufw allow ssh` e `sudo systemctl enable --now sshd`.

---

[← Anterior](09-drivers-video.md) · [Índice](README.md) · [Próximo →](11-aur.md)
