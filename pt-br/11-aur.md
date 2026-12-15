# 11. AUR e yay

O AUR (Arch User Repository) é um repositório mantido pela comunidade. Ele guarda receitas (`PKGBUILD`) para montar pacotes que não estão nos repositórios oficiais. O `yay` automatiza esse processo.

> Os pacotes do AUR não são revisados pelo Arch. Leia o `PKGBUILD` antes de instalar e desconfie de pacotes sem uso ou recém-criados.

## Instalar o yay

Rode como o seu usuário, **sem** `sudo`:

```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
less PKGBUILD
makepkg -si
cd ..
rm -rf yay
```

- `git clone` baixa a receita.
- `less PKGBUILD` mostra o que ela vai fazer (`q` para sair).
- `makepkg -si` monta o pacote, instala as dependências e o instala.
- As duas últimas linhas apagam a pasta usada.

## Usar

```bash
yay -S NOME_DO_PACOTE   # instalar
yay                     # atualizar tudo, inclusive o AUR
```

---

Pronto. Você tem um Arch enxuto e funcional.

---

[← Anterior](10-pacotes-essenciais.md) · [Índice](README.md)
