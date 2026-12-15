# 6. Configurar o sistema

Todos os comandos deste capítulo rodam dentro do `arch-chroot`.

## Fuso horário

```bash
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
hwclock --systohc
```

A primeira linha define o fuso. Troque pela sua região e cidade (use Tab para ver as opções). A segunda grava a hora no relógio da placa-mãe.

## Idioma e formatos

O locale define o idioma e o formato de datas, números e moeda.

```bash
nano /etc/locale.gen
```

Apague o `#` do começo das linhas que você quer:

```text
en_US.UTF-8 UTF-8
pt_BR.UTF-8 UTF-8
```

No `nano`, `Ctrl+W` pesquisa, `Ctrl+S` salva e `Ctrl+X` sai.

Gere os locales e escolha o padrão:

```bash
locale-gen
echo "LANG=pt_BR.UTF-8" > /etc/locale.conf
```

Para o sistema em inglês, use `LANG=en_US.UTF-8`.

## Teclado

Para o layout continuar ABNT2 depois de reiniciar:

```bash
echo "KEYMAP=br-abnt2" > /etc/vconsole.conf
mkinitcpio -P
```

O `mkinitcpio -P` recria o initramfs, o pequeno sistema que carrega antes do principal, já com o seu teclado. Se o seu teclado é US, use `KEYMAP=us`.

## Nome do computador

```bash
echo "NOME_DO_PC" > /etc/hostname
nano /etc/hosts
```

No arquivo `hosts`, acrescente:

```text
127.0.0.1   localhost
::1         localhost
127.0.1.1   NOME_DO_PC
```

## Senhas e usuário

Senha do administrador (root):

```bash
passwd
```

Crie o seu usuário e a senha dele. Troque `USUARIO` pelo nome que quiser, em letras minúsculas:

```bash
useradd -m -G wheel -s /bin/bash USUARIO
passwd USUARIO
```

- `-m` cria a pasta pessoal.
- `-G wheel` coloca o usuário no grupo que poderá usar `sudo`.
- `-s /bin/bash` define o terminal dele.

Ao digitar a senha, nada aparece na tela. É normal. Use senhas diferentes para o root e para o usuário.

## Liberar o sudo

```bash
EDITOR=nano visudo
```

Procure `wheel` e apague o `#` desta linha:

```text
%wheel ALL=(ALL:ALL) ALL
```

Salve e saia. Use sempre o `visudo` para este arquivo: ele confere erros antes de salvar.

## Ativar a rede

```bash
systemctl enable NetworkManager
```

As maiúsculas importam. O `enable` faz o serviço iniciar em todo boot.

---

[← Anterior](05-instalar-base.md) · [Índice](README.md) · [Próximo →](07-bootloader.md)
