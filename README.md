Fucina 2 (2.0.0-f0.33)
Fucina è un motore per fare giochi insieme alle IA. L'IA scrive le regole, il motore le fa girare sempre nello stesso modo (deterministico), e una persona guarda, prova e decide. Il primo gioco sarà War Z, uno strategico con orde di zombie in città, ma il motore vale per tanti giochi.

Fucina 1 (AI\fucina): la vecchia versione per il browser, ferma alla 1.13. Non serve più: si può archiviare.
Fucina 2 (AI\fucina2): la versione attuale, un programma per Windows in Rust con Bevy. Usa ancora il modo di scrivere le regole in JavaScript della 1.13.
Le parti
Core (crates/fucina-core): città, orde fino a 100.000 zombie e oltre, suono, corpi. Niente grafica.
Regole JS (crates/fucina-js, js/): le regole di ogni gioco. Moduli pronti per civili, traffico, squadre, base e zone.
Vista (crates/fucina-bevy): la grafica. Disegna lo stato, ma non lo cambia.
Lab (crates/fucina-lab): le prove senza finestra, cioè bot, misure, controlla, foto e il server MCP per le IA.
Studio (tasto F12 nel gioco): la finestra degli attrezzi.
Blender (strumenti/blender/): gli script che fanno i nostri modelli (personaggi, mezzi, edifici) senza aprire Blender.
Come si usa
La prima installazione è spiegata in docs/COSA-SERVE.md. Dopo, basta un doppio clic:

COMPILA.bat: compila tutto. Va lanciato dopo ogni aggiornamento dei file.
GIOCA.bat: il gioco di prova, cioè un quartiere con civili, squadre, mezzi e infetti.
CONTROLLA.bat (sul fisso) e CONTROLLA-PORTATILE.bat: tutte le prove. Devono finire con TUTTO OK.
Nello Studio (F12) si parte dalla scheda Guida. Le schede servono a:

vedere e cambiare i dati dal vivo;
mettere e togliere cose (Sandbox);
dipingere la mappa;
tornare indietro nel tempo (Timeline);
fare prove automatiche;
ricaricare le regole al volo.
In più ci sono annulla e rifai (Ctrl+Z / Ctrl+Y), le viste della camera e le maniglie per spostare le squadre. Tutto resta nel replay.

Un gioco è una cartella in esempi\ con fucina.json e i file JS delle regole. Per partire, guarda esempi\prova.

Cartelle
fucina2\: il codice e i documenti. È la cartella da sincronizzare tra i due PC.
FucinaTestData\: tutto quello che il motore genera (compilazione, prove, scene, foto). Non va sincronizzata e si può cancellare.
Regole del progetto
Sempre deterministico. Dopo ogni modifica si lanciano cargo test e controlla.
I modelli sono nostri o con licenza CC0 (vedi modelli/LICENZE.md).
Il design è originale: ci si ispira, ma non si copia. Solo giocatore singolo.
Documenti
docs/PASSAGGIO.md: da qui parte chi riprende il lavoro. Contiene lo stato, il piano e le decisioni.
docs/COSA-SERVE.md: come installare e avviare, i tasti e come è fatto il codice.
docs/LAB.md: i comandi del Lab.
docs/MODELLI.md: modelli e Blender.
Prossimi passi
Attrezzi dello Studio per costruire.
Motore per città grandi: grafo delle strade, città a tasselli, orde fuori schermo, città da OpenStreetMap.
73 mezzi italiani, tra terra, aria e mare.
War Z.