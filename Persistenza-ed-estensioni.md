# Persistenza ed estensioni

## Salvataggio

L'applicazione desktop usa un singolo file `partita.properties` in `.rovine-di-vesper` nella cartella utente. Il file è UTF-8. Il formato 2 contiene versione, identificatore di campagna, nome e archetipo dell'eroe, salute, pozioni, indice della stanza a partire da zero, salute del nemico e disponibilità dell'abilità. La fase è calcolata a partire da questi valori. I file del formato 1 vengono letti assegnandoli alla campagna Vesper e passano al formato 2 al salvataggio successivo. Il diario appartiene alla sessione di gioco.

La scrittura avviene in un file temporaneo nella stessa cartella, poi il file viene spostato atomicamente sulla destinazione. Il filesystem deve supportare l'operazione. Un nuovo salvataggio sostituisce quello precedente. Il caricamento verifica la versione, i tipi e i vincoli del dominio. Poi `Gioco` risolve l'identificatore della campagna e verifica che lo stato si trovi tra due stanze.

```mermaid
flowchart LR
    A["Salva · FinestraGioco"] --> B["Gioco · verifica la fase"]
    B --> C["ArchivioPartite · contratto"]
    C --> D["ArchivioPartiteSuFile · scrive le proprietà"]
    D --> E["partita.properties"]
```

## Estensioni

| Estensione | Punto di integrazione |
| --- | --- |
| Frontend web | Aggiungere controller HTTP che chiamino `Gioco` sul server. Associare ogni partita al giocatore e tradurre le risposte in dati per il client. |
| Frontend mobile | Creare una UI che invii i comandi al servizio web e visualizzi le risposte. Le regole restano nel dominio Java sul server. |
| Database | Implementare `ArchivioPartite` con lettura e scrittura su database e fornire la nuova implementazione a `Gioco`. Per più utenti, l'archivio può ricevere l'identità del giocatore al momento della configurazione della sessione. |
| Nuova campagna | Aggiungere a `CatalogoCampagne` una `Campagna` con identificatore univoco e nuove stanze. Il menu legge il catalogo e `Gioco` usa lo stesso motore per tutte le campagne. Per mostrare una nuova illustrazione, aggiungere il file `<id>.jpg` in `src/main/resources/illustrazioni`. Se cambia l'ordine delle stanze già pubblicate, occorre migrare gli indici dei salvataggi o introdurre identificatori stabili per le stanze. |
| Nuove azioni di combattimento | Aggiungere il comando in `Azione`, implementarne l'effetto in `RegoleGioco` e renderlo disponibile nell'interfaccia. Se aumentano le azioni, i relativi effetti possono diventare implementazioni di un'interfaccia dedicata. |

## Verifiche

`./gradlew build` esegue i test JUnit. Per verificare il flusso dalla GUI, avvia `./gradlew run`, seleziona Il Faro delle Maree, supera la prima stanza e salva. Chiudi il gioco, riaprilo e seleziona Riprendi partita salvata. Il comando Avanza porta alla Scala del faro.
