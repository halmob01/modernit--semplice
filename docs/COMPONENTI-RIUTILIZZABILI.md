# Inventario dei componenti riutilizzabili — La catena della modernità

Analisi 2026-12-01 del ramo main (istantanea di origine del ramo della PR). Richiesta del docente: inventario trasversale. Solo documentazione, nessuna modifica a runtime, deploy o dati.

Applicazione monolitica in index.html: quiz in due parti e mappa causale esplorabile, con rivelazione progressiva delle frecce e rottura simbolica dei mattoni dell'ordine medievale. Non è un gestionale a turni. La funzione più originale è la visualizzazione delle relazioni causali costruita mediante le risposte.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario. I riferimenti sono ai sorgenti presenti o, quando dichiarato, a contratti/documentazione; non equivalgono a test eseguiti.

## Componenti

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| MS01 | [index.html](../index.html) | N, E1, E2, WALL_ORDER | Nodi dei fenomeni, archi/quesiti, elementi del muro | Mappe concettuali e successioni causali | E/A: estrarre schema JSON, verificare che archi e nodi siano validi e che la causalità non sia una semplificazione indebita |
| MS02 | [index.html](../index.html) | buildMap, xy, mk, drawEdge, arrowPts | SVG di nodi e archi rivelabili, coordinate a griglia | Visualizzazione progressiva di reti concettuali | E/A: separare grafo, layout e renderer; test cicli, label, responsive |
| MS03 | [index.html](../index.html) | buildWall, focusBrick, breakBrick | Muro metaforico di elementi progressivamente rimossi | Visualizzare trasformazioni strutturali | E/B: metafora specifica, non importare come regola storica universale |
| MS04 | [index.html](../index.html) | screenQ1, screenQ2, answer, reveal, next | Due serie di domande, feedback e sblocco visuale | Quiz con costruzione di un oggetto concettuale | E/A: separare valutazione e rendering; anche dopo errore finale si rivela il concetto; non confondere esplorazione e successo |
| MS05 | [index.html](../index.html) | shuffle, reset, score, stars | Ordine e punteggio primo/secondo tentativo; livelli di risultato | Feedback ludico formativo | D/B: pesi 10/5/0 e soglie da ritarare; seed e persistenza da aggiungere se richiesti |
| MS06 | [index.html](../index.html) | chainFrom | Visita in ampiezza degli archi uscenti con insieme dei nodi visitati | Esplorare effetti a valle di un concetto | P/A: funzione semplice legata a E1; parametrizzare grafo, verificare cicli e nodi mancanti |
| MS07 | [index.html](../index.html) | selectNode, screenFinal | Evidenzia archi entranti/uscenti e spiega origine ed effetti | Mappa navigabile, ripasso a rete | E/A: separare dati/DOM; focus e alternativa testuale, test tastiera |
| MS08 | [index.html](../index.html) | resultText, copyText, screenIntro | Riepilogo copiabile e avvio | Condivisione manuale senza backend | E/B: minimizzare identificativi, non introdurre tracking |

## Adozione

Da estrarre per primo: un componente grafo orientato con rivelazione degli archi e ispezione dei vicini, indipendente dal quiz. Può servire storia, filosofia, sistemi tecnici e mappe delle competenze. Usare il valutatore comune del corso-arabofoni oppure Laika per i quesiti, non duplicare il motore solo per ottenere un grafo. README assente nella lettura; questo documento è direttamente sotto docs/.

## Limiti e manutenzione

Analisi statica di sorgenti e contratti selezionati; non eseguiti test, browser, partite, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test; preferire moduli canonici condivisi a fork divergenti. Registrare adattamenti ed evidenze nel progetto ricevente. Aggiornare questo inventario quando cambiano le componenti.
