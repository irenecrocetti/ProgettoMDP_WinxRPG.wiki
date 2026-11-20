## Panoramica
 
L'applicazione è suddivisa in livelli con responsabilità distinte:
 
| Area | Package | Responsabilità |
|---|---|---|
| Avvio | `app` | Composizione delle dipendenze e avvio JavaFX |
| Applicazione | `application` | Casi d'uso e coordinamento del flusso di gioco |
| Dominio | `domain` | Regole, entità, combattimento, livelli, incantesimi ed effetti |
| Persistenza | `persistence` | Conversione dei dati e lettura/scrittura dei salvataggi |
| Interfaccia | `ui` | Schermate, navigazione, componenti e risorse grafiche |

## Flusso di dipendenze
 
`WinxApp` costruisce gli oggetti necessari e li collega: repository JSON, mapper, servizio di salvataggio, factory della sessione, servizio di gioco, navigatore e provider dei ritratti.
 
La UI dipende dai servizi applicativi e dai modelli che deve mostrare. Il dominio non dipende da JavaFX né da Jackson. Il package di persistenza conosce il dominio per convertirlo in dati serializzabili; il dominio non conosce il formato del file.
 
> **Diagramma delle dipendenze tra package.** Una freccia `A → B` significa «A usa B». Non ci sono dipendenze verso `ui` se non da `app`, e nessuna dipendenza uscente dal dominio. L'interfaccia `GameStorage` è definita in `application` ma implementata in `persistence` (`SaveService`): è così che il livello applicativo resta indipendente dal modo in cui si salva.

```mermaid
flowchart LR
    app --> ui
    app --> application
    app --> persistence
    ui --> application
    ui --> domain
    application --> domain
    persistence --> application
    persistence --> domain
```

## Livello applicativo
 
- **GameService** espone le operazioni di ciclo di vita della partita: nuova partita, caricamento, accesso alla sessione corrente e salvataggio.
- **GameSessionFactory** assembla una nuova sessione o ne ricostruisce una, centralizzando la configurazione dei contenuti iniziali.
- **GameSession** coordina progressione, avvio e completamento dei livelli e acquisti. Impedisce, tra le altre cose, lo shop durante una battaglia.
- **BattleController** orchestra il turno dal punto di vista del giocatore e restituisce report che la UI può visualizzare senza conoscere l'implementazione interna della battaglia.

## Dominio
 
Il dominio contiene oggetti con responsabilità specifiche:
 
- entità e relativi manager di stato;
- incantesimi e relativi comportamenti;
- effetti temporanei;
- combattimento, selezione di bersagli e scelta degli incantesimi nemici;
- livelli, condizioni di vittoria ed eventi;
- catalogo e regole dello shop.
Le interfacce `Level`, `Spell`, `Effect`, `TargetingStrategy` e `SpellChoiceStrategy` definiscono punti di variazione. Le implementazioni concrete forniscono comportamenti specifici.

## Interfaccia grafica
 
`SceneNavigator` cambia la schermata mostrata nello Stage e crea le view passando loro servizi e dipendenze. `Navigator` astrae la navigazione. Le view non implementano le regole del combattimento o della progressione: inoltrano le azioni ai controller/servizi e aggiornano la presentazione.
 
## Principi di progettazione adottati
 
- **Responsabilità separate:** regole di gioco, presentazione e persistenza sono in package distinti.
- **Dipendenza da astrazioni:** `GameService` usa `GameStorage`; `SaveService` usa `SaveRepository`.
- **Strategy:** le strategie di scelta incantesimo e bersaglio possono essere sostituite.
- **Factory/Registry:** le factory costruiscono personaggi e sessioni; il registro raccoglie i livelli.
- **DTO/Snapshot:** gli oggetti persistenti non sono gli oggetti vivi del dominio.
Queste separazioni rendono possibile introdurre altre interfacce o infrastrutture senza riscrivere le regole centrali. L'analisi puntuale rispetto ai principi SOLID e ai pattern è nella [Sezione 7](#7-principi-solid-e-pattern-di-progettazione).

## Responsabilità individuate
 
Questa tabella risponde alla domanda «quale classe è responsabile di che cosa?» e permette di trovare subito dove intervenire per una modifica.
 
| Responsabilità | Classi |
|---|---|
| Rappresentare un combattente (nome, HP, incantesimi, effetti) | `Entity`, `Winx`, `Villain` e i personaggi concreti |
| Tenere HP, stamina, XP e livello | `StatusManager`, `WinxStatusManager`, `InvulnerableStatusManager` |
| Gestire il ciclo di vita degli effetti (applica, fonde, scade) | `EffectManager`, `Effect` e le sue implementazioni |
| Creare gli effetti del catalogo | `StatusEffects` |
| Descrivere che cosa fa un incantesimo, quanto costa, a chi è rivolto | `Spell`, `WinxSpell`, `VillainSpell`, `SpellProfile`, `SpellCost`, `SpellBeahavior`, `WinxSpells` |
| Regole di una battaglia: turni, bersagli validi, vittoria | `Battle` |
| Regole automatiche di round: preparazione e rigenerazione stamina | `BattleManager` |
| Decidere le azioni dei nemici | `SpellChoiceStrategy`, `TargetingStrategy` e implementazioni |
| Eventi di scena che modificano la battaglia | `BattleEvent`, `BattleContext`, `DarkarHalfLifeEvent` |
| Definire i livelli e la loro sequenza | `Level`, `TrixLevel`, `DarkarLevel`, `ValtorLevel`, `LevelRegistry` |
| Regole di acquisto degli incantesimi | `SpellShop`, `PurchaseResult` |
| Regole di progressione: sblocco livelli, XP, avanzamento | `GameSession` |
| Ciclo di vita della partita (nuova, carica, salva) | `GameService` |
| Costruire partite nuove o ripristinate | `GameSessionFactory`, `WinxFactory` |
| Sequenza del turno dal punto di vista del giocatore | `BattleController` e i suoi risultati (`TurnReport`, `SpellOption`, `LevelOutcome`, `ActionResult`) |
| Tradurre partita ↔ dati persistenti | `GameSessionMapper`, `GameSnapshot`, `WinxSnapshot` |
| Leggere e scrivere sul supporto | `SaveRepository`, `JsonSaveRepository` |
| Collegare applicazione e persistenza | `SaveService` (implementa `GameStorage`) |
| Mostrare schermate e componenti | `MainMenuView`, `LevelSelectView`, `BattleView`, `ShopView`, `CombatantCard`, `Dialogs` |
| Trasformare i report in testo del registro | `TurnReportFormatter` |
| Navigare tra le schermate | `Navigator`, `SceneNavigator` |
| Risorse grafiche e stile | `PortraitProvider`, `PortraitKeys`, `Theme` |
| Comporre l'applicazione | `WinxApp` |
 
---