Winx RPG è un gioco di ruolo a turni in Java ispirato all'universo Winx, dotato di interfaccia grafica JavaFX e sistema di persistenza implementato attraverso file JSON.

Il progetto è stato sviluppato come elaborato finale per il corso di Metodologie di Programmazione del corso di Informatica dell'Università di Camerino.

Il giocatore controlla Bloom, Stella e Tecna, affronta livelli con nemici progressivamente più impegnativi, ottiene punti esperienza (XP), aumenta il livello delle Winx e acquista nuovi incantesimi.

Il codice applicativo è nel package `it.unicam.cs.mpgc.rpg130573`, organizzato nei package `app`, `application`, `domain`, `persistence` e `ui`. Le risorse grafiche sono in `src/main/resources`.

## Obiettivi di progettazione

La logica di gioco non dipende da JavaFX: i casi d'uso sono esposti da servizi e controller applicativi, mentre la UI li invoca e ne presenta i risultati. La persistenza è isolata dietro interfacce, così da poter cambiare il supporto senza modificare il dominio.

## Indice 

La documentazione è articolata nelle seguenti sezioni:
1. Funzionalità;
2. Architettura e responsabilità;
3. Classi e interfacce;
4. Organizzazione dei dati e persistenza;
5. Estensioni future;
6. Dichiarazione d'uso di strumenti AI;
7. Appendice: dati di gioco.