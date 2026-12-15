# Impressoras e scanners

```bash
sudo pacman -S --needed cups cups-filters ghostscript system-config-printer avahi nss-mdns
sudo systemctl enable --now cups.socket avahi-daemon
```

- `cups`: o sistema de impressão.
- `cups-filters`: converte documentos para o formato da impressora.
- `ghostscript`: processa PostScript e PDF.
- `system-config-printer`: janela para adicionar impressoras.
- `avahi` e `nss-mdns`: encontram impressoras na rede.

## Impressora de rede

Edite `/etc/nsswitch.conf` e, na linha `hosts:`, coloque `mdns_minimal [NOTFOUND=return]` antes de `resolve` (ou de `dns`).

Com o `ufw` ligado, libere a descoberta:

```bash
sudo ufw allow mdns
```

Adicione a impressora pelo `system-config-printer` ou em `http://localhost:631`. Impressoras recentes costumam funcionar sem driver.

## Só se precisar

- `gutenprint`: drivers para várias Canon, Epson e outras antigas.
- `hplip`: impressoras HP.
- `cups-pdf`: impressora virtual que gera PDF.
- `sane` e `sane-airscan`: scanner de multifuncionais.
