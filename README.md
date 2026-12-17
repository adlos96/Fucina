<div align="center">

# Fucina 2

**Motore di giochi fatto per lavorare con le IA · A game engine built to work with AI**

![versione](https://img.shields.io/badge/versione-2.0.0--f0.33-e89238)
![Rust](https://img.shields.io/badge/Rust-Bevy%200.20-1b1f24)
![regole](https://img.shields.io/badge/regole-JavaScript-f7df1e)
![deterministico](https://img.shields.io/badge/deterministico-sì-3fb950)
![piattaforma](https://img.shields.io/badge/Windows-10%2F11-0078d4)

[Italiano](#italiano) · [English](#english)

</div>

---

## Italiano

> L'IA scrive le regole, il motore le fa girare **sempre nello stesso modo**, una persona guarda, prova e decide.
> Il primo gioco sarà **War Z**, uno strategico con orde di zombie in città, ma il motore vale per tanti giochi.

### Indice
[Fucina 1 e 2](#fucina-1-e-2) · [Le parti](#le-parti) · [Come si usa](#come-si-usa) · [Studio](#lo-studio-f12) · [Cartelle](#cartelle) · [Regole](#regole-del-progetto) · [Documenti](#documenti) · [Prossimi passi](#prossimi-passi)

### Fucina 1 e 2
| | Cartella | Cos'è |
|---|---|---|
| **Fucina 1** (1.13) | `AI\fucina` | La vecchia versione per il browser (JS + three.js). Non serve più: si può archiviare. |
| **Fucina 2** | `AI\fucina2` | Il programma per Windows (Rust + Bevy). Usa le regole JavaScript della 1.13. |

### Le parti
| Parte | Dove | Cosa fa |
|---|---|---|
| **Core** | `crates/fucina-core` | Città, orde fino a oltre 100.000 zombie, suono, corpi. Niente grafica. |
| **Regole JS** | `crates/fucina-js`, `js/` | Le regole di ogni gioco, con moduli pronti per civili, traffico, squadre, base e zone. |
| **Vista** | `crates/fucina-bevy` | La grafica: disegna lo stato, ma non lo cambia. |
| **Lab** | `crates/fucina-lab` | Le prove senza finestra: bot, misure, `controlla`, foto e server MCP per le IA. |
| **Studio** | tasto `F12` | La finestra degli attrezzi accanto al gioco. |
| **Blender** | `strumenti/blender/` | Gli script che fanno i nostri modelli: personaggi, mezzi, edifici e anteprime. |

### Come si usa
La prima installazione è spiegata in [`docs/COSA-SERVE.md`](docs/COSA-SERVE.md). Dopo basta un doppio clic:

| File | Cosa fa |
|---|---|
| `COMPILA.bat` | Compila tutto. Va lanciato dopo ogni aggiornamento dei file. |
| `GIOCA.bat` | Il gioco di prova: un quartiere con civili, squadre, mezzi e infetti. |
| `CONTROLLA.bat` | Tutte le prove sul PC fisso. Devono finire con **TUTTO OK**. |
| `CONTROLLA-PORTATILE.bat` | Le stesse prove sul portatile, con la soglia di 30 FPS. |

Dalla riga di comando:
```bat
fucina-vista --gioco esempi/prova --studio      :: gioco + Studio
fucina-lab regole --gioco esempi/prova          :: partite dei bot, senza grafica
fucina-lab controlla --vista                    :: il controllo completo
```

### Lo Studio (F12)
| Scheda | A cosa serve |
|---|---|
| Guida | Ti dice cosa fare e apre la scheda giusta. |
| Catalogo | Scegli un modello dall'anteprima, poi lo metti con un clic nel gioco. |
| Sandbox · Mappa | Metti o togli infetti, civili, squadre, veicoli ed esplosioni; dipingi strade ed edifici. |
| Ispettore · Scena | Vedi i dati e li cambi dal vivo. |
| Timeline | Torni indietro o vai avanti nel tempo della partita. |
| Prove · Gioco · Console | Fai test automatici, ricarichi le regole al volo, salvi scene di prova. |

**Scorciatoie:** `Ctrl+Z` / `Ctrl+Y` annullano e rifanno · **Viste** salva le posizioni della camera · le **maniglie** spostano e ruotano le squadre. Tutto resta nel replay.

### Cartelle
```
AI\
├── fucina2\          codice e documenti (da sincronizzare tra i PC)
│   ├── crates\  js\  esempi\  modelli\  dati\  strumenti\  docs\
└── FucinaTestData\   tutto ciò che il motore genera (si può cancellare)
```

### Regole del progetto
- **Sempre deterministico.** Dopo ogni modifica si lanciano `cargo test` e `controlla`.
- **Modelli** nostri o con licenza CC0: [`modelli/LICENZE.md`](modelli/LICENZE.md).
- **Design originale**: ci si ispira, non si copia. Solo giocatore singolo.

### Documenti
| File | Per |
|---|---|
| [`docs/PASSAGGIO.md`](docs/PASSAGGIO.md) | **Partire da qui**: lo stato, il piano e le decisioni. |
| [`docs/COSA-SERVE.md`](docs/COSA-SERVE.md) | Installare, avviare, i tasti, com'è fatto il codice. |
| [`docs/LAB.md`](docs/LAB.md) · [`docs/MODELLI.md`](docs/MODELLI.md) | I comandi del Lab; modelli e Blender. |

### Prossimi passi
- [x] F0: le fondamenta (folle, regole, vista, Lab, modelli, Studio)
- [ ] Attrezzi dello Studio per costruire
- [ ] Città grandi: grafo delle strade, città a tasselli, orde fuori schermo, mappe da OpenStreetMap
- [ ] 73 mezzi italiani (terra, aria e mare)
- [ ] **War Z**

---

## English

> The AI writes the rules, the engine runs them **exactly the same every time**, a person watches, tests and decides.
> The first game will be **War Z**, a strategy game with zombie hordes in a city, but the engine is general-purpose.

### Parts
| Part | Where | What it does |
|---|---|---|
| **Core** | `crates/fucina-core` | City, hordes of 100,000+ zombies, sound, bodies. No graphics. |
| **JS rules** | `crates/fucina-js`, `js/` | Each game's rules, with ready-made modules: civilians, traffic, squads, base, zones. |
| **View** | `crates/fucina-bevy` | Bevy renderer: draws the state, never changes it. |
| **Lab** | `crates/fucina-lab` | Headless tests: bots, benchmarks, `controlla`, screenshots, MCP server for AI agents. |
| **Studio** | `F12` key | The tool window next to the game. |
| **Blender** | `strumenti/blender/` | Scripts that build our own models: characters, vehicles, buildings, previews. |

### Quick start
| File | Does |
|---|---|
| `COMPILA.bat` | Builds everything. Run it after every update. |
| `GIOCA.bat` | Opens the test game: a city block with civilians, squads, vehicles and infected. |
| `CONTROLLA.bat` | Full test run. It must end with **TUTTO OK**. |

The Studio (`F12`) has a catalogue, sandbox, map painter, live inspector, timeline, automated tests and hot-reloading of rules, plus undo/redo (`Ctrl+Z`/`Ctrl+Y`), camera bookmarks and move/rotate gizmos. Everything is recorded in the replay.

**Start with** [`docs/PASSAGGIO.md`](docs/PASSAGGIO.md) (Italian), which holds the state, the plan and the decisions.

<div align="center"><sub>Fucina 2 · regole deterministiche · modelli nostri o CC0 · design originale</sub></div>
