<div align="center">

# Fucina 2

**Motore di giochi fatto per lavorare con le IA - A game engine built to work with AI**

![versione](https://img.shields.io/badge/versione-2.0.0--f0.34-e89238)
![Rust](https://img.shields.io/badge/Rust-Bevy%200.20-1b1f24)
![regole](https://img.shields.io/badge/regole-JavaScript-f7df1e)
![deterministico](https://img.shields.io/badge/deterministico-si-3fb950)
![piattaforme](https://img.shields.io/badge/Windows%20%7C%20Linux-x64-0078d4)

[Italiano](#italiano) | [English](#english)

</div>

---

## Italiano

Fucina è un motore per giochi in 3D. L'IA scrive le regole in JavaScript, il motore le fa girare **sempre nello stesso modo** (stesso seme e stessi comandi danno la stessa partita), e una persona guarda, prova e decide dallo Studio.

**Indice:** [Cosa ci si fa](#cosa-ci-si-fa) | [Cosa sa fare](#cosa-sa-fare) | [Le parti](#le-parti) | [Installare](#installare) | [Usare su Windows](#usare-su-windows) | [Usare su Linux](#usare-su-linux) | [Studio](#lo-studio-f12) | [Cartelle](#cartelle) | [Regole](#regole-del-progetto) | [Documenti](#documenti) | [Prossimi passi](#prossimi-passi)

### Cosa ci si fa
Qualche esempio di gioco adatto a Fucina:
- uno strategico in tempo reale con **100.000 zombie** che invadono una città;
- uno strategico **a scala di città**, dove si passa dalla mappa intera alla singola strada senza caricamenti;
- una simulazione di **evacuazione** o di gestione delle emergenze, con folle e veicoli;
- un gioco tattico a squadre in ambiente urbano.

### Cosa sa fare
| Cosa | Come |
|---|---|
| **Folle enormi** | oltre 100.000 unità in tempo reale, con corpi che si ammucchiano e fanno da rampa |
| **Città** | griglia a caselle di 8 m, edifici, verde, ponti; **grafo delle strade** (incroci e tratti) per i percorsi lunghi |
| **Città a tasselli** | il dettaglio si costruisce solo vicino alla camera; da lontano basta la mappa tattica |
| **Strade** | marciapiedi, linea di mezzeria, passaggi pedonali, lampioni, veicoli fermi che bloccano il passaggio |
| **Suono** | una griglia del rumore: spari ed esplosioni attirano chi li sente |
| **Modelli** | glTF da Blender, animazioni cotte in texture (VAT) per migliaia di personaggi, resa pixel art accendibile |
| **Replay e salvataggi** | ogni partita si rigioca uguale; i salvataggi vecchi si leggono anche dopo gli aggiornamenti |
| **Prove automatiche** | bot, misure dei tempi e foto senza finestra, anche per le IA (server MCP) |

### Le parti
| Parte | Dove | Cosa fa |
|---|---|---|
| **Core** | `crates/fucina-core` | Città, grafo delle strade, folle, suono, corpi. Niente grafica. |
| **Regole JS** | `crates/fucina-js`, `js/` | Le regole di ogni gioco, con moduli pronti: folle di civili, traffico, squadre, basi, strade. |
| **Vista** | `crates/fucina-bevy` | La grafica: disegna lo stato, non lo cambia. |
| **Lab** | `crates/fucina-lab` | Senza finestra: bot, misure, `controlla`, foto, server MCP per le IA. |
| **Studio** | tasto `F12` | La finestra degli attrezzi accanto al gioco. |
| **Blender** | `strumenti/blender/` | Script che fanno i modelli: personaggi, veicoli, edifici, anteprime. |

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
| `GIOCA.bat` | Apre un gioco con la grafica. |
| `CONTROLLA.bat` | Tutte le prove del motore. Deve finire con **TUTTO OK**. |
| `CONTROLLA-PORTATILE.bat` | Le stesse prove con la soglia dei PC meno potenti (30 FPS). |

### Usare su Linux
Dalla cartella `fucina2` (al posto di `<gioco>` la cartella di un gioco, per esempio una di `esempi/`):
```sh
export CARGO_TARGET_DIR=../FucinaTestData/target   # la compilazione fuori dal codice
cargo build --release                               # compila (la prima volta 5-15 minuti)
B=../FucinaTestData/target/release
$B/fucina-vista --gioco <gioco> --studio            # gioco + Studio
$B/fucina-lab regole --gioco <gioco>                # partite dei bot, senza grafica
$B/fucina-lab controlla --vista                     # il controllo completo: TUTTO OK
cargo test --release                                # i test
```
I programmi vanno lanciati dalla cartella `fucina2`: i dati generati finiscono in `../FucinaTestData`.

### Lo Studio (F12)
| Scheda | A cosa serve |
|---|---|
| Guida | Ti dice cosa fare e apre la scheda giusta. |
| Catalogo | Scegli un modello dall'anteprima e lo metti con un clic nel gioco. |
| Sandbox, Mappa | Metti o togli unità, folle, veicoli, esplosioni; dipingi strade ed edifici. |
| Ispettore, Scena | Vedi i dati e li cambi dal vivo. |
| Timeline | Torni indietro o avanti nel tempo della partita. |
| Prove, Gioco, Console | Test automatici, regole ricaricate al volo, scene salvate. |

**Scorciatoie:** `Ctrl+Z` / `Ctrl+Y` annullano e rifanno; **Viste** salva le posizioni della camera; le **maniglie** spostano e ruotano le unità. Tutto resta nel replay.

### Cartelle
```
AI/
+-- fucina2/          codice e documenti
|   +-- crates/  js/  esempi/  modelli/  dati/  strumenti/  docs/
+-- FucinaTestData/   tutto quello che il motore genera (si può cancellare)
```

### Regole del progetto
- **Sempre deterministico.** Dopo ogni modifica: `cargo test` e `controlla`.
- **Modelli** nostri o con licenza CC0: [`modelli/LICENZE.md`](modelli/LICENZE.md).
- **Design originale**: ci si ispira, non si copia.

### Documenti
| File | Per |
|---|---|
| [`docs/PASSAGGIO.md`](docs/PASSAGGIO.md) | **Partire da qui**: stato, piano e decisioni. |
| [`docs/COSA-SERVE.md`](docs/COSA-SERVE.md) | Installare, avviare, i tasti, com'è fatto il codice. |
| [`docs/LAB.md`](docs/LAB.md), [`docs/MODELLI.md`](docs/MODELLI.md) | I comandi del Lab; modelli e Blender. |

### Prossimi passi
- [x] Fondamenta: folle, regole, vista, Lab, modelli
- [x] Studio: attrezzi per provare e costruire
- [x] Città grandi: grafo delle strade, città a tasselli, strade dettagliate
- [ ] Folle fuori schermo: gruppi che si muovono sul grafo delle strade e tornano visibili quando arriva la camera
- [ ] Città da OpenStreetMap
- [ ] Kit di veicoli da Blender (terra, aria, mare) e volo

---

## English

Fucina is a 3D game engine. The AI writes the rules in JavaScript, the engine runs them **exactly the same every time** (same seed and same commands give the same match), and a person watches, tests and decides from the Studio.

### What it is for
- a real-time strategy game with **100,000 zombies** overrunning a city;
- a **city-scale** strategy game that zooms from the whole map down to a single street with no loading;
- an **evacuation** or emergency-management simulation with crowds and vehicles;
- a squad-based tactics game in an urban setting.

### Features
Crowds of 100,000+ units with piling bodies; grid cities with a **road graph** for long-range pathing; **chunked cities** that build detail only near the camera; detailed streets (sidewalks, lane markings, crosswalks, street lights, parked vehicles that block the way); a noise grid; glTF models from Blender with baked vertex animation (VAT) and an optional pixel-art look; deterministic replays and version-proof saves; headless tests, benchmarks and screenshots, also for AI agents (MCP server).

### Parts
| Part | Where | What it does |
|---|---|---|
| **Core** | `crates/fucina-core` | City, road graph, crowds, sound, bodies. No graphics. |
| **JS rules** | `crates/fucina-js`, `js/` | Each game's rules, with ready-made modules: civilian crowds, traffic, squads, bases, roads. |
| **View** | `crates/fucina-bevy` | Bevy renderer: draws the state, never changes it. |
| **Lab** | `crates/fucina-lab` | Headless: bots, benchmarks, `controlla`, screenshots, MCP server for AI agents. |
| **Studio** | `F12` key | The tool window next to the game. |
| **Blender** | `strumenti/blender/` | Scripts that build the models: characters, vehicles, buildings, previews. |

### Install
Rust (rustup), a C/C++ compiler (Visual Studio Build Tools on Windows, `build-essential pkg-config` on Linux), up-to-date GPU drivers (Vulkan or DirectX 12) and Git. On Linux also: `libasound2-dev libudev-dev libx11-dev libxkbcommon-x11-0 libwayland-dev libvulkan1 mesa-vulkan-drivers`. Blender and Node.js are optional. The full table is in the Italian section above.

### Use
- **Windows:** double-click `COMPILA.bat` (build), `GIOCA.bat` (open a game), `CONTROLLA.bat` (full engine test run, must end with **TUTTO OK**).
- **Linux:** from the `fucina2` folder, `CARGO_TARGET_DIR=../FucinaTestData/target cargo build --release`, then `../FucinaTestData/target/release/fucina-vista --gioco <game folder> --studio`.

The Studio (`F12`) has a catalogue, sandbox, map painter, live inspector, timeline, automated tests and hot-reloading of rules, plus undo/redo (`Ctrl+Z`/`Ctrl+Y`), camera bookmarks and move/rotate gizmos. Everything is recorded in the replay.

**Start with** [`docs/PASSAGGIO.md`](docs/PASSAGGIO.md) (Italian): state, plan and decisions.

<div align="center"><sub>Fucina 2 - regole deterministiche - modelli nostri o CC0 - design originale</sub></div>
