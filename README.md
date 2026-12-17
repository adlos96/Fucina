<div align="center">

# Fucina 2

**Motore di giochi fatto per lavorare con le IA - A game engine built to work with AI**

![versione](https://img.shields.io/badge/versione-2.0.0--f0.33-e89238)
![Rust](https://img.shields.io/badge/Rust-Bevy%200.20-1b1f24)
![regole](https://img.shields.io/badge/regole-JavaScript-f7df1e)
![deterministico](https://img.shields.io/badge/deterministico-si-3fb950)
![piattaforme](https://img.shields.io/badge/Windows%20%7C%20Linux-x64-0078d4)

[Italiano](#italiano) | [English](#english)

</div>

---

## Italiano

L'IA scrive le regole, il motore le fa girare **sempre nello stesso modo**, una persona guarda, prova e decide.
Il primo gioco sarà **War Z** (strategico con orde di zombie in città), ma il motore vale per tanti giochi.

**Indice:** [Le parti](#le-parti) | [Installare](#installare) | [Usare su Windows](#usare-su-windows) | [Usare su Linux](#usare-su-linux) | [Studio](#lo-studio-f12) | [Cartelle](#cartelle) | [Regole](#regole-del-progetto) | [Documenti](#documenti) | [Prossimi passi](#prossimi-passi)

### Le parti
| Parte | Dove | Cosa fa |
|---|---|---|
| **Core** | `crates/fucina-core` | Città, orde fino a oltre 100.000 zombie, suono, corpi. Niente grafica. |
| **Regole JS** | `crates/fucina-js`, `js/` | Le regole di ogni gioco. Moduli pronti: civili, traffico, squadre, base, zone. |
| **Vista** | `crates/fucina-bevy` | La grafica: disegna lo stato, non lo cambia. |
| **Lab** | `crates/fucina-lab` | Prove senza finestra: bot, misure, `controlla`, foto, server MCP per le IA. |
| **Studio** | tasto `F12` | La finestra degli attrezzi accanto al gioco. |
| **Blender** | `strumenti/blender/` | Script che fanno i nostri modelli: personaggi, mezzi, edifici, anteprime. |

### Installare
| Cosa | Serve a | Windows (PowerShell) | Linux (Debian/Ubuntu) |
|---|---|---|---|
| **Rust** (rustup) | compilare | `winget install Rustlang.Rustup` | `curl https://sh.rustup.rs -sSf \| sh` |
| **Compilatore C/C++** | Rust e QuickJS | `winget install Microsoft.VisualStudio.2022.BuildTools` (con "Sviluppo di applicazioni desktop C++") | `sudo apt install build-essential pkg-config` |
| **Librerie di sistema** | finestra, audio, input | già in Windows | `sudo apt install libasound2-dev libudev-dev libx11-dev libxkbcommon-x11-0 libwayland-dev` |
| **Driver video** (Vulkan o DirectX 12) | la grafica | driver aggiornati della scheda video | `sudo apt install libvulkan1 mesa-vulkan-drivers` (o il driver NVIDIA) |
| Git | scaricare il codice | `winget install Git.Git` | `sudo apt install git` |
| Blender 4.x (facoltativo) | rifare i modelli | `winget install BlenderFoundation.Blender` | `sudo apt install blender` |
| Node.js LTS (facoltativo) | esportare città | `winget install OpenJS.NodeJS.LTS` | `sudo apt install nodejs` |

La riga completa per i Build Tools e cosa fare se `cargo` non risponde sono in [`docs/COSA-SERVE.md`](docs/COSA-SERVE.md).

### Usare su Windows
Doppio clic sui file nella cartella `fucina2`:

| File | Cosa fa |
|---|---|
| `COMPILA.bat` | Compila tutto (la prima volta 5-15 minuti). Va rilanciato dopo ogni aggiornamento dei file. |
| `GIOCA.bat` | Il gioco di prova: un quartiere con civili, squadre, mezzi e infetti. |
| `CONTROLLA.bat` | Tutte le prove (PC fisso). Deve finire con **TUTTO OK**. |
| `CONTROLLA-PORTATILE.bat` | Le stesse prove sul portatile, con la soglia di 30 FPS. |

### Usare su Linux
Dalla cartella `fucina2`:
```sh
export CARGO_TARGET_DIR=../FucinaTestData/target   # la compilazione fuori dal codice
cargo build --release                               # compila (la prima volta 5-15 minuti)
B=../FucinaTestData/target/release
$B/fucina-vista --gioco esempi/prova --studio       # gioco + Studio
$B/fucina-lab regole --gioco esempi/prova           # partite dei bot, senza grafica
$B/fucina-lab controlla --vista                     # il controllo completo: TUTTO OK
cargo test --release                                # i test
```
I programmi vanno lanciati dalla cartella `fucina2`: i dati generati finiscono in `../FucinaTestData`.

### Lo Studio (F12)
| Scheda | A cosa serve |
|---|---|
| Guida | Ti dice cosa fare e apre la scheda giusta. |
| Catalogo | Scegli un modello dall'anteprima e lo metti con un clic nel gioco. |
| Sandbox, Mappa | Metti o togli infetti, civili, squadre, veicoli, esplosioni; dipingi strade ed edifici. |
| Ispettore, Scena | Vedi i dati e li cambi dal vivo. |
| Timeline | Torni indietro o avanti nel tempo della partita. |
| Prove, Gioco, Console | Test automatici, regole ricaricate al volo, scene di prova salvate. |

**Scorciatoie:** `Ctrl+Z` / `Ctrl+Y` annullano e rifanno; **Viste** salva le posizioni della camera; le **maniglie** spostano e ruotano le squadre. Tutto resta nel replay.

### Cartelle
```
AI/
+-- fucina2/          codice e documenti (da sincronizzare tra i PC)
|   +-- crates/  js/  esempi/  modelli/  dati/  strumenti/  docs/
+-- FucinaTestData/   tutto quello che il motore genera (si può cancellare)
```

### Regole del progetto
- **Sempre deterministico.** Dopo ogni modifica: `cargo test` e `controlla`.
- **Modelli** nostri o con licenza CC0: [`modelli/LICENZE.md`](modelli/LICENZE.md).
- **Design originale**: ci si ispira, non si copia. Solo giocatore singolo.

### Documenti
| File | Per |
|---|---|
| [`docs/PASSAGGIO.md`](docs/PASSAGGIO.md) | **Partire da qui**: stato, piano e decisioni. |
| [`docs/COSA-SERVE.md`](docs/COSA-SERVE.md) | Installare, avviare, i tasti, com'è fatto il codice. |
| [`docs/LAB.md`](docs/LAB.md), [`docs/MODELLI.md`](docs/MODELLI.md) | I comandi del Lab; modelli e Blender. |

### Prossimi passi
- [x] F0: le fondamenta (folle, regole, vista, Lab, modelli)
- [x] Studio: attrezzi per provare e costruire
- [ ] Città grandi: grafo delle strade, città a tasselli, orde fuori schermo, mappe da OpenStreetMap
- [ ] 73 mezzi italiani (terra, aria e mare)
- [ ] **War Z**

---

## English

The AI writes the rules, the engine runs them **exactly the same every time**, a person watches, tests and decides.
The first game will be **War Z** (a strategy game with zombie hordes in a city), but the engine is general-purpose.

### Parts
| Part | Where | What it does |
|---|---|---|
| **Core** | `crates/fucina-core` | City, hordes of 100,000+ zombies, sound, bodies. No graphics. |
| **JS rules** | `crates/fucina-js`, `js/` | Each game's rules, with ready-made modules: civilians, traffic, squads, base, zones. |
| **View** | `crates/fucina-bevy` | Bevy renderer: draws the state, never changes it. |
| **Lab** | `crates/fucina-lab` | Headless tests: bots, benchmarks, `controlla`, screenshots, MCP server for AI agents. |
| **Studio** | `F12` key | The tool window next to the game. |
| **Blender** | `strumenti/blender/` | Scripts that build our own models: characters, vehicles, buildings, previews. |

### Install
Rust (rustup), a C/C++ compiler (Visual Studio Build Tools on Windows, `build-essential pkg-config` on Linux), up-to-date GPU drivers (Vulkan or DirectX 12) and Git. On Linux also: `libasound2-dev libudev-dev libx11-dev libxkbcommon-x11-0 libwayland-dev libvulkan1 mesa-vulkan-drivers`. Blender and Node.js are optional. The full table is in the Italian section above.

### Use
- **Windows:** double-click `COMPILA.bat` (build), `GIOCA.bat` (test game), `CONTROLLA.bat` (full test run, must end with **TUTTO OK**).
- **Linux:** from the `fucina2` folder, `CARGO_TARGET_DIR=../FucinaTestData/target cargo build --release`, then `../FucinaTestData/target/release/fucina-vista --gioco esempi/prova --studio`.

The Studio (`F12`) has a catalogue, sandbox, map painter, live inspector, timeline, automated tests and hot-reloading of rules, plus undo/redo (`Ctrl+Z`/`Ctrl+Y`), camera bookmarks and move/rotate gizmos. Everything is recorded in the replay.

**Start with** [`docs/PASSAGGIO.md`](docs/PASSAGGIO.md) (Italian): state, plan and decisions.
