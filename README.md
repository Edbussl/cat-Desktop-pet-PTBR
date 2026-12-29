<div align="center">

# 🐾 Cat Cursor Pet

**Português** | [English](README.md) | [Tiếng Việt](README.vi.md)

[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/thanhphu3495-hub/cat-Desktop-pet/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20M1--M4-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/thanhphu3495-hub/cat-Desktop-pet/releases/latest)
[![Rust](https://img.shields.io/badge/Rust-Native%20~1.4MB-DEA584?style=flat-square&logo=rust&logoColor=black)](#compilar-a-partir-do-código-fonte)

[![License](https://img.shields.io/github/license/thanhphu3495-hub/cat-Desktop-pet?style=flat-square&color=22c55e)](LICENSE)
[![Release](https://img.shields.io/github/v/release/thanhphu3495-hub/cat-Desktop-pet?style=flat-square&color=3b82f6)](https://github.com/thanhphu3495-hub/cat-Desktop-pet/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/thanhphu3495-hub/cat-Desktop-pet/total?style=flat-square&color=16a34a)](https://github.com/thanhphu3495-hub/cat-Desktop-pet/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/thanhphu3495-hub/cat-Desktop-pet/build-release.yml?style=flat-square&label=build)](https://github.com/thanhphu3495-hub/cat-Desktop-pet/actions)

</div>

<p align="center">
  <img src="docs/demo.gif" alt="Cat Cursor Pet — Demonstração de Revisão 3D ao Vivo" width="760" />
  <br />
  <sub><em>100% renderizado por código a partir do motor 3D real — <a href="docs/CatCursorPet_Review.mp4">Assista ao MP4 em HD 1280×720 com efeitos sonoros reais de gato</a></em></sub>
</p>

| 12 Gatos 3D Procedurais | Painel de Controle Rápido |
| :---: | :---: |
| <img src="docs/preview.png" alt="12 Gatos 3D Procedurais" width="560" /> | <img src="docs/panel.png" alt="Painel de Controle Rápido" width="230" /> |

**Cat Cursor Pet** é um companheiro de desktop 3D procedural, **nativo em Rust** e ultraleve (~1,4 MB), para **Windows 10/11** e **macOS Apple Silicon (M1–M4)**. Um gato 3D animado segue o seu cursor sem interrupções em vários monitores, estica-se para carregar arquivos e pastas por cima das prévias de arrastar do sistema, brinca com um novelo de lã com física 3D sem clicar nas janelas embaixo, e fica completamente fora do caminho enquanto você trabalha.

---

## ⬇️ Download

Baixe os binários pré-compilados mais recentes diretamente em **[Releases](https://github.com/thanhphu3495-hub/cat-Desktop-pet/releases/latest)**:

| Plataforma | Pacote | Tamanho | Início Rápido |
| :--- | :--- | :---: | :--- |
| **Windows 10 / 11 (x64)** | [`CatCursorPet-Windows-x64.zip`](https://github.com/thanhphu3495-hub/cat-Desktop-pet/releases/latest) | **~800 KB** | Extraia → clique duas vezes em **`CatCursorPet.exe`** (não precisa instalar nenhum runtime) |
| **macOS Apple Silicon (M1–M4)** | [`CatCursorPet-macOS-M4.dmg`](https://github.com/thanhphu3495-hub/cat-Desktop-pet/releases/latest) | **~2 MB** | Abra o `.dmg` → arraste **`CatCursorPet.app`** para **Applications** |

> 💡 **Primeira execução no macOS (M1–M4):**
> 1. Clique com o botão direito em `CatCursorPet.app` → **Abrir** (ou *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*).
> 2. Conceda a permissão de **Acessibilidade** uma vez (*Ajustes do Sistema → Privacidade e Segurança → Acessibilidade → CatCursorPet*) para habilitar cliques globais, rolagem no trackpad, arrastar arquivos no Finder, bloqueio de clique no novelo e os atalhos `Ctrl + 1..9`.

---

## ✨ Recursos

- **Host nativo em Rust ultraleve (~1,4 MB, ~20 MB de RAM)**: incorpora o motor 3D completo, efeitos sonoros em MP3, 12 ícones de bandeja e hooks nativos de entrada Win32 / CoreGraphics em um único binário leve — **zero travamentos do cursor** mesmo com mouses de jogos de 1000 Hz.
- **12 gatos 3D procedurais** com coleiras 3D envolvendo o pescoço com teste de profundidade e sinos ancorados pela gravidade, que permanecem fixos em todas as viradas e na pose de sono enrolado:
  - **6 raças 3D personalizadas**: *Kitsune de Cauda Dupla* (orelhas altas de raposa + duas caudas fofas independentes), *Scottish Fold Mochi* (orelhas dobradas para baixo + flor de sakura nas costas), *Calico Bobtail* (bobtail japonês com pompom), *Ragdoll Fofo* (babado 3D no peito + olhos de safira), *Shorthair Rechonchudo* (bochechas redondas de pelúcia + cauda grossa) e *Starlight Galaxy* (orelhas longas de espírito + lua crescente e nebulosa).
  - **6 pelagens clássicas**: *Preto, Tigrado Laranja, Branco Neve, Cinza Fumaça, Creme e Tuxedo*.
- **Arrastar arquivos, pastas e janelas**: segure o botão esquerdo do mouse para arrastar qualquer arquivo, pasta ou janela — o gato estica as patas dianteiras até ele, elevando-se automaticamente acima das prévias de arrastar do sistema (`SysDragImage` no Windows / `CGScreenSaverWindowLevel` no macOS).
- **Novelo de lã 3D que não deixa clicar através**: clique e arraste o novelo diretamente sem clicar sem querer em aplicativos embaixo (cliques na área do novelo são bloqueados no nível do hook do sistema operacional); clique com o botão direito no novelo para chutá-lo de brincadeira.
- **Multimonitor contínuo e sem cintilação**: anda livremente por configurações com vários monitores (e pelos Spaces do macOS e apps em tela cheia), repassa todas as rolagens e arrastos de barra de rolagem sem problemas, e fixa o `sRGB` para evitar a cintilação de brilho do HDR/MPO no Windows 11.
- **Painel de Controle Rápido**: clique no ícone do gato na bandeja do sistema do Windows ou na barra de menus do macOS para trocar de raça, redimensionar (`65%–200%`), ativar/desativar sons, criar `+1 Gato Extra` ou ativar a inicialização com o sistema.

---

## ⌨️ Atalhos Globais (`Ctrl + 1..9`)

| Atalho | Ação | Atalho | Ação |
| :---: | :--- | :---: | :--- |
| **`Ctrl + 1`** | **Miau!** (com balão de quadrinhos) | **`Ctrl + 6`** | Percorre os 12 gatos |
| **`Ctrl + 2`** | Ronronar e girar com corações flutuantes | **`Ctrl + 7`** | Trocar modo (*Seguir / Livre / Dormir*) |
| **`Ctrl + 3`** | Giro tonto e queda | **`Ctrl + 8`** | Ativar/desativar o spinner de **Carregamento** na testa |
| **`Ctrl + 4`** | Espreguiçar longo | **`Ctrl + 9`** | Ocultar / Mostrar gato |
| **`Ctrl + 5`** | Jogar um novelo novo | *(Opcional)* | Pode ser trocado para `Ctrl + Alt + 1..9` no Painel Rápido |

---

## 🛠️ Compilar a partir do Código-Fonte

```bash
# Windows 10 / 11 (x64)
cd rust
cargo build --release

# macOS Apple Silicon (M1–M4) — gera CatCursorPet.app assinado e CatCursorPet-macOS-M4.dmg
sh BUILD_MACBOOK_M4.command
```

---

## ⭐ Histórico de Estrelas

[![Gráfico do Histórico de Estrelas](https://api.star-history.com/svg?repos=thanhphu3495-hub/cat-Desktop-pet&type=Date)](https://star-history.com/#thanhphu3495-hub/cat-Desktop-pet&Date)

## 📄 Licença

Cat Cursor Pet é open source sob a [Licença MIT](LICENSE).

## Pet rastejante com VRM (experimental)

Coloque qualquer modelo `.vrm` em `data/vrm/` (ao lado do executável), abra o painel rápido e escolha **Tipo de pet -> VRM (rastejando com 4 patas)** e o modelo. O personagem rasteja sobre as quatro patas seguindo o cursor, com um andar trotado procedural — sem necessidade de arquivos de animação. Os modelos não são incluídos; você fornece os seus.
