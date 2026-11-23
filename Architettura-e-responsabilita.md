# Architettura e responsabilità

Tutte le classi e le interfacce, compresi i test, appartengono al package `it.unicam.cs.mpgc.rpg126365`. La colonna Area indica il ruolo architetturale. Il dominio è indipendente da Swing e dal file di salvataggio. Il livello applicativo usa il dominio e dichiara l'interfaccia di persistenza. L'avvio desktop fornisce al livello applicativo l'implementazione su file.

| Area | Tipo | Responsabilità |
| --- | --- | --- |
| dominio | `Archetipo` | Definisce i valori di salute, attacco e abilità di Guerriero e Mago. |
| dominio | `Azione` | Rappresenta le tre azioni disponibili in un turno. |
| dominio | `Fase` | Rappresenta combattimento, intervallo tra stanze, vittoria o sconfitta. |
| dominio | `Eroe` | Contiene nome, archetipo, salute e pozioni. Valida i dati dell'eroe alla costruzione. |
| dominio | `Stanza` | Descrive una stanza e le caratteristiche del nemico. |
| dominio | `Partita` | Rappresenta uno stato immutabile, con l'identificatore della campagna, l'eroe, l'indice della stanza, la salute del nemico e la disponibilità dell'abilità. |
| dominio | `Campagna` | Raggruppa identificatore stabile, nome visualizzato e lista ordinata di stanze. |
| dominio | `CatalogoCampagne` | Definisce le campagne disponibili nell'applicazione desktop. |
| dominio | `EsitoTurno` | Raccoglie il nuovo stato, l'azione e i valori effettivi di danno e cura. |
| dominio | `RegoleGioco` | Crea lo stato iniziale, risolve le azioni e i contrattacchi, ricava la fase dallo stato e gestisce l'avanzamento. |
| applicazione | `ArchivioPartite` | Definisce le operazioni di salvataggio e caricamento. Il caricamento distingue un salvataggio assente da un errore di lettura. |
| applicazione | `Gioco` | Espone le operazioni alla UI, seleziona il motore per identificatore di campagna e controlla che il salvataggio e la ripresa avvengano tra due stanze. |
| persistenza | `ArchivioPartiteSuFile` | Traduce lo stato in proprietà UTF-8, lo scrive su disco e lo ricostruisce in lettura. |
| desktop | `FinestraGioco` | Coordina menu, combattimento, diario, comandi da tastiera e conferma di uscita. Traduce gli esiti strutturati in messaggi. |
| desktop | `Stile` | Definisce colori, tipografia, pulsanti, stati di selezione e barre della salute di Swing. |
| desktop | `VedutaCampagna` | Carica e ridimensiona le illustrazioni locali e applica una sfumatura per mantenere leggibile il testo sovrapposto. |
| desktop | `AvvioDesktop` | Configura il catalogo, il percorso del salvataggio e l'archivio. Apre la finestra sul thread di Swing. |
| dominio (test) | `RegoleGiocoTest` | Verifica colpo finale, disponibilità dell'abilità e valori effettivi di cura e danno. |
| applicazione (test) | `GiocoTest` | Verifica salvataggio e ripresa tra sessioni, lettura del formato precedente e rifiuto di stati non validi. |

La responsabilità singola tiene separate le regole di gioco, la persistenza e la presentazione. Il costruttore di `Gioco` riceve un `ArchivioPartite`, applicando l'inversione delle dipendenze. Il contratto dell'archivio contiene due operazioni che ogni implementazione deve poter offrire. La lista di stanze permette di cambiare campagna mantenendo il motore. Ogni turno aggiorna soltanto lo stato dell'eroe e del nemico corrente.
