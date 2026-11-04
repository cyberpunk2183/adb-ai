<p align="center">
  <img src="docs/img/brasil.gif" alt="Bandeira do Brasil" width="640">
</p>

<p align="center">
  🇧🇷 <strong>Feito com orgulho por brasileiros</strong> 🇧🇷
</p>

# ADB-AI 🇧🇷

**Você fala. A casa obedece.**

> *"põe o YouTube na TV"*
> *"pausa isso aí"*
> *"o que tá na tela da sala?"*
> *"põe um alarme às 7:30 no meu celular"*

O ADB-AI liga os aparelhos Android que você já tem — a TV, a TV box, o celular,
o tablet — ao agente de IA que você já usa. Você pede com as suas palavras; o
aparelho faz. Sem comprar hardware, sem conta na nuvem, sem app de fabricante:
só a ponte de depuração que o Android traz de fábrica há quinze anos, embrulhada
de um jeito que um agente consegue segurar o controle remoto.

É o mais perto de ter um Jarvis na sala que dá pra montar em cinco minutos, com
os aparelhos que já estão na sua casa.

[![Upload Python Package](https://github.com/cyberpunk2183/adb-ai/actions/workflows/python-publish.yml/badge.svg)](https://github.com/cyberpunk2183/adb-ai/actions/workflows/python-publish.yml)
[![Licença: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)
![Zero dependências](https://img.shields.io/badge/dependencies-zero-brightgreen.svg)
<!-- [![PyPI](https://img.shields.io/pypi/v/adb-ai.svg)](https://pypi.org/project/adb-ai/) — descomente quando o pacote for publicado no PyPI -->

[Instalação](#começando) · [Plugar no seu agente](#plugar-no-seu-agente) · [Comandos](#comandos) · [Tutorial](docs/TUTORIAL.md) · [O que dá pra fazer](docs/RECIPES.md) · [Usar com IA](docs/AGENTS.md) · [Como funciona](docs/HOW-IT-WORKS.md) · [Problemas](docs/TROUBLESHOOTING.md) · [English](README.md)

![adb-ai no terminal: varre a rede, conecta na TV, abre o YouTube e confere se está tocando](docs/img/hero.svg)

Um pacote Python sem dependência nenhuma, igual no Windows, Linux, macOS e
Termux, com três portas de entrada:

- um **servidor MCP** — pro Claude, Codex, Cursor ou qualquer coisa que fale
  MCP. É esse que faz as frases lá de cima funcionarem.
- uma **skill do Claude Code** — a mesma coisa, pra quem prefere que o agente
  dirija a linha de comando.
- uma **CLI** que funciona sozinha: `adb-ai open netflix`. Dá pra usar em
  script, e serve pra você conferir que algo funciona antes de deixar um agente
  mexer.

> A documentação detalhada está em inglês para alcançar mais gente. Este arquivo
> cobre o essencial em português; os comandos são os mesmos.

## Funciona assim de verdade

O agente pesquisa "eminem" no YouTube da TV enquanto, no celular, abre o Termux,
roda `pkg update` e põe um timer de 15 minutos — tudo na mesma sessão:

![adb-ai controlando uma TV e um celular ao mesmo tempo: busca no YouTube na TV, Termux e um timer no celular](docs/img/adb-ai-demo.gif)

<!-- TODO: GIF demo: pedido no agente → TV reagindo -->

O menu de uma TV, a calculadora de um celular só com toques, um timer posto pela
linha de comando e uma nota digitada no app de notas — tudo capturado pelo
próprio ADB-AI:

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/img/demo-tv-home.png" height="360" alt="Tela inicial de uma Android TV"><br>
      O menu da TV que você dirige com <code>home</code>, <code>down</code>, <code>ok</code>
    </td>
    <td align="center" width="50%">
      <img src="docs/img/demo-phone-calculator.png" height="360" alt="Calculadora mostrando 144 dividido por 12"><br>
      <code>144 ÷ 12</code>, digitado com <code>adb-ai tap</code>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/img/demo-phone-timer.png" height="360" alt="App de relógio contando a partir de dez minutos"><br>
      <code>adb-ai timer 10m --label ADB-AI</code>
    </td>
    <td align="center" width="50%">
      <img src="docs/img/demo-phone-note.png" height="360" alt="Uma nota digitada no app de notas"><br>
      <code>adb-ai text</code> numa nota nova
    </td>
  </tr>
</table>

## Começando

```bash
git clone https://github.com/cyberpunk2183/adb-ai
cd adb-ai
```

Então escolha um:

```bash
./install.sh        # Linux, macOS, Termux — instala o que faltar, perguntando antes
.\install.ps1       # Windows (PowerShell)
pip install .       # se você já tem o adb e prefere fazer na mão
```

Use `--check` (`-Check` no Windows) pra só ver o que falta, sem mexer em nada.
Sem instalar também funciona: `python -m adbai ...` roda direto da pasta. Passo
a passo para cada sistema: **[docs/INSTALL.md](docs/INSTALL.md)**.

Depois conecte um aparelho e experimente:

```bash
adb-ai doctor                             # está tudo certo?
adb-ai scan                               # acha o aparelho na rede
adb-ai connect 192.168.0.42 --alias tv    # conecta e salva o apelido "tv"
adb-ai open youtube                       # abre app por apelido, pacote ou pedaço do nome
adb-ai youtube "lofi hip hop"             # busca sem brigar com o teclado da tela
```

**O IP vai mudar.** É DHCP: a TV que era `.42` ontem pode ser `.60` hoje. Deu
*No route to host*? Roda `adb-ai scan` e conecta de novo — é pra isso que o
`scan` existe.

### Plugar no seu agente

É pra isso que o projeto existe: uma linha, e seu agente controla seus
aparelhos.

**Claude Code**

```bash
claude mcp add adb-ai -- adb-ai mcp
```

**Claude Desktop** — `claude_desktop_config.json`

```json
{
  "mcpServers": {
    "adb-ai": {
      "command": "adb-ai",
      "args": ["mcp"]
    }
  }
}
```

**Codex CLI** — `~/.codex/config.toml`

```toml
[mcp_servers.adb_ai]
command = "adb-ai"
args = ["mcp"]
```

**Cursor** — `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "adb-ai": {
      "command": "adb-ai",
      "args": ["mcp"]
    }
  }
}
```

Qualquer outro cliente MCP segue o mesmo formato. Chegam 30 ferramentas: achar
na rede, conectar, teclas, toques, apps, URLs, busca no YouTube, alarme, timer,
volume, liga/desliga, estado, print (que volta como imagem pro modelo olhar),
espelho da tela pra você acompanhar ao vivo, a tela ao vivo para o agente
([docs/LIVE.md](docs/LIVE.md)), várias ações numa chamada só, e shell.

O `adb_shell` roda **qualquer** comando no aparelho — `dumpsys`, `pm`, `am`,
`settings`, `content` — como usuário shell, sem root. Isso é de propósito: é o
que permite ao agente fazer o que as outras ferramentas não cobrem. Também é a
única que pode mexer no aparelho de um jeito que você não pediu; se for demais
pro seu caso, desligue:

```json
{
  "mcpServers": {
    "adb-ai": {
      "command": "adb-ai",
      "args": ["mcp"],
      "env": { "ADBAI_NO_SHELL": "1" }
    }
  }
}
```

Usando Claude Code e prefere que ele dirija a CLI direto? Copie a skill:

```bash
mkdir -p ~/.claude/skills && cp -r skills/adb-ai ~/.claude/skills/
```

Aí é só falar, com as palavras que você usa em casa:

> *põe o YouTube na TV*
> *pausa isso aí*
> *o que tá na tela da sala?*
> *põe um alarme às 7:30 no meu celular*

Caminhos por cliente e solução de problemas: **[docs/AGENTS.md](docs/AGENTS.md)**
e [`skills/README.md`](skills/README.md).

## Ligar a depuração no aparelho

É aqui que todo mundo trava. **Nada conecta antes disso.**

- **Android TV / TV box:** Configurações → Preferências do dispositivo → Sobre →
  clique em **Versão** sete vezes → volte → **Opções do desenvolvedor** → ative
  **Depuração por rede** (ou *Depuração ADB*/*USB*, conforme o aparelho).
- **Celular/tablet:** Configurações → Sobre → toque em **Número da versão** sete
  vezes → Opções do desenvolvedor → **Depuração sem fio**. No Android 11+
  precisa parear uma vez, e o caminho mais curto é pela câmera:

  ```bash
  adb-ai pair            # desenha um QR; o celular lê e pareia sozinho
  adb-ai pair --mirror   # o mesmo, e a tela abre assim que conectar
  ```

  No celular: *Depuração sem fio → Parear usando QR code*. Não se digita nada —
  nem IP, nem porta, nem os seis dígitos. Pareia e conecta de uma vez.

  O `--mirror` emenda direto no scrcpy: um celular novo sai do QR code para uma
  janela na sua mesa em um comando só. Vale igual em `adb-ai scan --mirror` e
  `adb-ai connect <ip> --mirror`. O scrcpy é opcional, então quando ele falta —
  e no Termux, onde não roda de jeito nenhum — o pareamento é informado do mesmo
  jeito e só a janela fica de fora.

  Dá pra parear digitando também: `adb-ai pair IP:PORTA CÓDIGO`, com o IP:porta
  que aparece **dentro** do diálogo do código, que é diferente do de cima.

  Se der `protocol fault`, seu `adb` foi compilado sem mDNS (é o caso do Termux)
  e **nenhuma das duas formas funciona nesse binário**: confira com
  `adb mdns check` e veja a [solução](docs/TROUBLESHOOTING.md).

Na primeira conexão **o aparelho mostra um aviso** perguntando se permite este
computador. Marque *Sempre permitir* e aceite — sem isso não conecta.

## O que você precisa

**Python 3.9+** e o binário **`adb`** (Android platform-tools). Só isso — o
`requirements.txt` não tem nenhuma dependência dentro, porque tudo aqui é
biblioteca padrão. Mas o **adb não é um pacote Python**, então o `pip` não
instala ele:

| Sistema | Como instalar o adb |
|---|---|
| Termux (Android) | `pkg install android-tools python` |
| Debian/Ubuntu | `sudo apt install adb` |
| Fedora | `sudo dnf install android-tools` |
| Arch | `sudo pacman -S android-tools` |
| macOS | `brew install android-platform-tools` |
| Windows | `winget install Google.PlatformTools` |

Se o adb estiver num lugar incomum, aponte `ADBAI_ADB` pro binário.

<details>
<summary><strong>Opcional: <code>scrcpy</code></strong> — só pra <code>mirror</code> e <code>record</code> (não funciona no Termux)</summary>

Necessário só pra `adb-ai mirror` e `adb-ai record`, que mostram a tela do
aparelho ao vivo numa janela. Nada mais depende dele.

| Sistema | Como instalar o scrcpy |
|---|---|
| Debian/Ubuntu | `sudo apt install scrcpy` |
| Fedora | `sudo dnf install scrcpy` |
| Arch | `sudo pacman -S scrcpy` |
| macOS | `brew install scrcpy` |
| Windows | `winget install Genymobile.scrcpy` |
| Termux (Android) | **não funciona** — veja abaixo |

**No Termux o scrcpy não roda.** Não está no repositório padrão, e o caminho do
X11 (x11-repo + app Termux:X11) também não resolve — espelhar um celular no
próprio celular não é pra isso que a ferramenta serve. O `adb-ai` avisa isso em
português claro em vez de te entregar um erro de SDL, e todo o resto funciona
normal: no celular, quem mostra a tela é o `adb-ai shot`. Pra espelhar, rode o
`adb-ai` de um desktop na mesma rede.

</details>

<details>
<summary><strong>Opcional: <code>ffmpeg</code></strong> — screenshots menores pros agentes</summary>

Com ele, uma screenshot que teria megabytes é reduzida antes de o modelo ver —
a imagem chega mais rápido e diz a mesma coisa. `pkg install ffmpeg`, `sudo apt
install ffmpeg`, `brew install ffmpeg`, `winget install Gyan.FFmpeg`. Diferente
do scrcpy, funciona no Termux também. Sem ele nada quebra: as screenshots vão em
tamanho cheio, como antes.

</details>

<details>
<summary>Exemplo de saída do <code>adb-ai doctor</code></summary>

O `adb-ai doctor` confere tudo a qualquer momento e te diz como arrumar o que
estiver faltando:

```console
$ adb-ai doctor
adb-ai 0.1.0 on Linux (Linux-6.8.0-x86_64-with-glibc2.39)

[ok  ] Python 3.12.3
[ok  ] adb found
       /usr/bin/adb
[ok  ] Android Debug Bridge version 1.0.41
[warn] no devices connected
       'adb-ai scan' looks for them on your network
[ok  ] config: /home/you/.config/adb-ai/config.json
       default device: none set  |  aliases: none
[ok  ] scrcpy found - scrcpy 3.1
       /usr/bin/scrcpy

ready to go.
```

</details>

## Comandos

Todo comando aceita `-d <apelido|serial>`; sem ele, usa o aparelho padrão. O
`ADBAI_DEVICE` também funciona.

**Aparelhos e conexão**

| Comando | O que faz |
|---|---|
| `adb-ai devices` | lista o que o adb conhece |
| `adb-ai scan [192.168.0.]` | acha aparelhos na rede local; `--mirror` conecta no encontrado e abre o scrcpy |
| `adb-ai pair` | pareia um celular Android 11+ pelo QR code; `--png code.png` também grava o código num arquivo, `--mirror` abre o scrcpy ao conectar |
| `adb-ai connect <ip> [--alias tv]` | conecta, e opcionalmente salva o apelido; `--mirror` abre o scrcpy ao conectar |
| `adb-ai use <apelido\|serial>` | define o aparelho padrão |
| `adb-ai alias [nome] [alvo]` | nomeia um aparelho, ou lista os nomes |

**Teclas e texto**

| Comando | O que faz |
|---|---|
| `adb-ai key home \| ok \| play \| ...` | aperta teclas, em ordem; `-n` repete, `--pace 120` manda uma chamada por tecla para menus que perdem teclas |
| `adb-ai keys` | lista todos os nomes de tecla |
| `adb-ai text "oi"` | digita no campo que está em foco |

**Apps**

| Comando | O que faz |
|---|---|
| `adb-ai apps [--all]` | pacotes instalados |
| `adb-ai open netflix` | abre por apelido, pacote ou pedaço do nome |
| `adb-ai close netflix` | força o fechamento |
| `adb-ai url <url> [--app <pkg>]` | abre uma URL ou deep link |
| `adb-ai youtube <busca>` | busca no YouTube, sem teclado na tela |

**Tela, estado e mídia**

| Comando | O que faz |
|---|---|
| `adb-ai state [--json]` | app em foco, tela, reprodução |
| `adb-ai shot [out.png]` | screenshot (`-` escreve no stdout); `--max-size 1024` reduz (precisa de ffmpeg) |
| `adb-ai mirror [--view-only]` | vê a tela ao vivo (precisa de scrcpy) |
| `adb-ai record [out.mp4]` | grava a tela, sem janela |
| `adb-ai volume up\|down\|mute\|set N` | volume |
| `adb-ai off \| on` | apaga ou acende a tela |

**Diagnóstico e saídas de emergência**

| Comando | O que faz |
|---|---|
| `adb-ai doctor` | confere Python, adb, aparelhos e config |
| `adb-ai shell <cmd>` | adb shell cru, pra qualquer coisa não coberta |
| `adb-ai mcp` | roda o servidor MCP no stdio |

## Por que não usar o `adb` direto?

- **O DHCP troca o IP dos aparelhos** — o `scan` acha de novo, com sockets
  puros, sem nmap, igual no Windows e no Termux.
- **Tem aparelho que corrompe a própria screenshot** — várias TVs Android
  imprimem lixo do driver antes do PNG; o `shot` sempre corta até o cabeçalho.
- **Nem todo aparelho tem `grep` que funcione** — a leitura é feita em Python
  no seu computador. Só o `state`, que é o comando que um agente mais usa, tenta
  primeiro o `grep` do aparelho e cai sozinho pro jeito lento quando não dá —
  nada *depende* de pipe no aparelho.
- **Nomes de tecla e de pacote são impossíveis de decorar** — `adb-ai key ok`
  em vez de `adb shell input keyevent KEYCODE_DPAD_CENTER`.
- **"Funcionou?"** — `adb-ai state` responde numa chamada só.

## Limites, responsabilidade e aviso legal

Isto é um controle remoto, não um desbloqueio. Serve para aparelhos **seus**,
com depuração ligada por você, na **sua** rede. Não contorna DRM, paywall nem
restrição de conta. E não alcança aparelho que ninguém abriu: a depuração ADB
fica atrás de um menu escondido e de um aviso que alguém precisa aceitar na
tela do próprio aparelho, presencialmente.

Dito isso — **qualquer ferramenta que controla aparelhos pela rede pode ser mal
usada**, e esta não é exceção: o `scan` varre uma faixa de rede, e controlar
muitos aparelhos é esta ferramenta num laço. Os autores não apoiam esse uso e
não se responsabilizam por ele. Leia o **[DISCLAIMER.md](DISCLAIMER.md)** antes
de usar. Em resumo:

- use só em aparelhos que são seus ou que você tem autorização para administrar;
- **ADB por TCP não tem autenticação** depois de autorizado — nunca exponha a
  porta 5555 na internet e desligue a depuração quando terminar;
- vem **sem garantia nenhuma**: você roda, você assume o resultado.

**Apontar isso para um celular é uma decisão bem maior que apontar para uma
TV.** Acesso ADB a um celular é o mesmo alcance que você tem com ele destravado
na mão: qualquer app, qualquer campo de texto, print de qualquer coisa na tela —
inclusive código de 2FA. Leia
[Phones are not TVs](DISCLAIMER.md#phones-are-not-tvs).

Política de segurança e checklist: **[SECURITY.md](SECURITY.md)**.

## Desenvolvimento

```bash
python -m unittest discover -s tests
ruff check .
```

A suíte de testes não precisa de aparelho conectado. Contribuições são bem-vindas
— em especial apelidos de apps de fora do Brasil e dos EUA, e correções para
quirks de aparelho como o da screenshot acima. Veja
**[CONTRIBUTING.md](CONTRIBUTING.md)**.

## Licença

MIT © 2026 cyberpunk2183 🇧🇷
