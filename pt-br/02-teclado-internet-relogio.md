# 2. Teclado, internet e relógio

## Layout do teclado

O instalador começa com o teclado americano (US). Para o teclado brasileiro ABNT2:

```bash
loadkeys br-abnt2
```

Para ver todos os layouts disponíveis (aperte `q` para sair):

```bash
localectl list-keymaps
```

## Aumentar a letra (opcional)

```bash
setfont ter-120b
```

Para uma letra ainda maior, use `ter-132b`. As fontes ficam em `/usr/share/kbd/consolefonts/`.

## Internet

Teste se já existe conexão:

```bash
ping -c 3 archlinux.org
```

O `ping` envia 3 mensagens ao site. Se aparecerem respostas, pule para o relógio. Por cabo, a internet costuma funcionar sozinha.

### Wi-Fi com o iwctl

Na ISO, o Wi-Fi é configurado com o `iwctl`.

```bash
iwctl
```

Dentro dele (troque `wlan0` se o seu dispositivo tiver outro nome):

```text
device list
station wlan0 scan
station wlan0 get-networks
station wlan0 connect "NOME_DA_REDE"
exit
```

- `device list` mostra o nome da sua placa de Wi-Fi.
- `scan` procura redes, e `get-networks` mostra o que foi encontrado.
- `connect` pede a senha e conecta.

Se a placa aparecer como desligada, rode `rfkill unblock wifi` fora do `iwctl`.

Teste de novo com `ping -c 3 archlinux.org`.

## Relógio

O instalador sincroniza o relógio sozinho quando há internet. Confira:

```bash
timedatectl
```

Procure a linha `System clock synchronized: yes`. Um relógio errado causa erros de assinatura ao baixar pacotes. Se estiver `no`, rode `timedatectl set-ntp true`.

---

[← Anterior](01-preparacao.md) · [Índice](README.md) · [Próximo →](03-particionamento.md)
