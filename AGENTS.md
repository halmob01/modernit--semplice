# Istruzioni per gli agenti

## Riuso rapido: cosa c'è in questa repository

Quiz con mappa causale progressivamente esplorabile.

**Da recuperare o valutare:** `index.html` (MS01–MS07): nodi e archi, `buildMap`, `drawEdge`, `chainFrom`, `selectNode`, rivelazione delle relazioni e feedback; MS08: export testuale.

**Da non copiare / limiti:** Estrarre grafo, layout e renderer, non tutto il monolite. Evitare di trattare una causalità didattica semplificata come necessaria o un quiz come gestionale.

**Inventario completo:** [docs/COMPONENTI-RIUTILIZZABILI.md](docs/COMPONENTI-RIUTILIZZABILI.md). Gli ID rimandano alle voci con percorsi, API, dipendenze, applicazioni e priorità. Leggere il sorgente e i test al commit scelto prima di importare; questo indice è autosufficiente e non richiede altri cataloghi.

## Controllo di riuso prima dell'implementazione

Prima di progettare un nuovo motore, componente o funzionalità riutilizzabile, consultare [l'inventario locale](docs/COMPONENTI-RIUTILIZZABILI.md). Verificare sorgenti e test, non solo il nome del progetto. Registrare nella decisione di riuso o ADR del progetto: requisiti e comportamento da preservare; candidati con repo, file e commit; lacune, licenze e dipendenze; scelta motivata fra riuso, adattamento, estensione e nuovo; prove effettive e limiti. Se non si ha accesso, dichiararlo senza presumere l'assenza di alternative. Non semplificare una meccanica richiesta per adattarla al motore più comodo. Non copiare segreti, dati, servizi o riferimenti privati in output pubblici. Rispettare i vincoli locali e le decisioni approvate; questo controllo non autorizza modifiche ulteriori.
