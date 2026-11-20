## Menu e gestione della partita

-   **Nuova partita:** crea una sessione con Bloom, Stella e Tecna, al livello iniziale e senza livelli completati.
-   **Continua:** ricostruisce la sessione dall'ultimo salvataggio disponibile.
-   **Salvataggio:** salva i progressi quando non è in corso una battaglia.
-   **Salvataggio automatico:** viene tentato dopo il completamento vittorioso di un livello e dopo un acquisto nello shop.

## Selezione dei livelli e progressione

Il gioco base contiene tre livelli registrati in `LevelRegistry`: Trix, Darkar e Valtor. Il primo livello è disponibile all'inizio; il successivo si sblocca al primo completamento del precedente. I livelli già superati possono essere rigiocati.

Alla vittoria, ogni Winx riceve gli XP rilasciati dai nemici presenti alla fine dello scontro. Alla prima vittoria su un livello, tutte le Winx avanzano anche di un livello. Rigiocare un livello già completato assegna gli XP, ma non ripete l'avanzamento di livello.

> **Avanzamento di livello:** il livello massimo di una Winx è 3. Ogni avanzamento aumenta di 20 punti sia gli HP massimi sia la stamina massima. In caso di sconfitta non cambia nulla; HP e stamina sono comunque ripristinati al massimo all'inizio di ogni battaglia, quindi non esiste una «cura» tra uno scontro e l'altro da gestire.

### Livelli del gioco base
 
| # | Livello | Nemici | Condizione di vittoria | Evento speciale | XP per Winx |
|---|---|---|---|---|---|
| 1 | Le Trix | Icy, Darcy, Stormy | Tutti i nemici sconfitti | — | 150 |
| 2 | Darkar | Darkar | Darkar sconfitto (anche se Dark Bloom è ancora presente) | `DarkarHalfLifeEvent` | 200 |
| 3 | Valtor | Valtor | Valtor sconfitto | — | 300 |
 
Le statistiche complete di nemici e incantesimi sono nell'[Appendice A](#appendice-a-dati-di-gioco).

## Combattimento a turni

-   Le Winx agiscono nell'ordine del gruppo.
-   Ogni Winx può lanciare un incantesimo se lo possiede, ha stamina sufficiente e dispone di un bersaglio valido.
-   Gli incantesimi possono agire su sé stessi, alleati o nemici.
-   Un lancio non valido non consuma il turno.
-   Una Winx può riposare per recuperare stamina e passare il turno.
-   Dopo che le Winx hanno agito, i nemici vivi eseguono le proprie azioni; quindi inizia un nuovo round.
-   La stamina si rigenera a ogni round e il riposo fornisce un recupero aggiuntivo.
-   Gli effetti temporanei possono modificare danni, precisione e stato dei combattenti.
-   I livelli possono introdurre eventi speciali durante il combattimento.

La battaglia termina quando è soddisfatta la condizione di vittoria del livello oppure quando nessuna Winx è viva. Abbandonare lo scontro non assegna ricompense.

### Regole del combattimento in dettaglio
 
**Struttura di un round**
 
1. **Inizio round.** Si controllano gli eventi del livello non ancora scattati (ognuno scatta al massimo una volta per battaglia); ogni Winx viva rigenera 3 punti di stamina; il turno torna alla prima Winx viva. Le Winx KO vengono saltate.
2. **Turno delle Winx**, una alla volta. La Winx sceglie un incantesimo (e un bersaglio, se serve) oppure riposa (+15 stamina). Subito dopo la sua azione si applicano gli effetti attivi su di lei (danni nel tempo) e se ne riduce la durata.
3. **Turno dei nemici.** Ogni nemico vivo sceglie un incantesimo e un bersaglio vivo (nella versione base, a caso), poi i suoi effetti attivi vengono applicati e ridotti di durata. Il turno nemico si interrompe appena la battaglia è finita.
4. **Fine round.** Se la battaglia non è finita, inizia il round successivo.
**Precisione.** Gli incantesimi delle Winx vanno sempre a segno: il loro limite è il costo in stamina (20, 30 o 40). Gli incantesimi dei nemici invece hanno un tiro di precisione: colpiscono se un numero casuale tra 0 e 99 è inferiore alla precisione effettiva del nemico, cioè quella di base meno le penalità degli effetti attivi (es. *Blindness*).
 
**Effetti.** Due effetti con lo stesso nome non si sommano: vengono fusi, mantenendo il valore più forte e aggiornando la durata. Effetti con nomi diversi coesistono. La durata include il turno in cui l'effetto viene applicato.
 
| Effetto | Tipo | Comportamento |
|---|---|---|
| *Burn*, *Electrify*, *Frost*, *Sickness* | Danno nel tempo | Alla fine del turno del bersaglio toglie HP direttamente: **ignora gli scudi** |
| *Blindness* | Riduzione precisione | Abbassa la precisione effettiva di un nemico |
| *Shield* | Scudo | Riduce una percentuale del danno in arrivo per un numero massimo di colpi o di turni, quello che finisce prima |
 
**Evento di Darkar.** All'inizio di un round, se Darkar è vivo e ha il 50% o meno dei suoi HP, scatta una sola volta l'evento: le Pixie vengono liberate (le Winx rimaste ricevono uno scudo da 3 turni, 50% di riduzione, 2 colpi), ma Bloom viene catturata, esce dallo scontro e al suo posto entra **Dark Bloom**, un nemico invulnerabile che non rilascia XP. Per questo la vittoria del livello dipende solo dalla sconfitta di Darkar. Bloom, pur uscita dalla battaglia, resta nel gruppo e riceve gli XP a fine livello.

## Shop degli incantesimi

Ogni Winx dispone del proprio XP e può acquistare soltanto incantesimi appartenenti al suo personaggio. Un acquisto è possibile se:

1.  l'incantesimo è presente nel catalogo;
2.  non è già posseduto;
3.  il livello della Winx raggiunge il livello di sblocco;
4.  gli XP sono sufficienti.

Lo shop distingue gli incantesimi già acquistabili da quelli che richiedono un livello maggiore e comunica gli eventuali motivi per cui un acquisto non è riuscito.

## Interfaccia

L'interfaccia JavaFX mette a disposizione menu principale, selezione dei livelli, schermata di battaglia e shop. Durante lo scontro mostra ritratti, HP, stamina, effetti attivi, bersagli selezionabili e registro delle azioni.