# SafePass
**Progettazione di Software Sicuro · progetto universitario**

SafePass studia come concedere a una persona l'accesso a una risorsa interna **per il solo tempo necessario**, con approvazione separata e decisioni tracciabili.

## Come funzionerebbe
1. Il richiedente seleziona la risorsa, indica il motivo e propone una durata.
2. Un responsabile autorizzato per quella risorsa approva o rifiuta. Il richiedente non può approvare la propria richiesta.
3. Se approvato, l'accesso è valido solo nel periodo previsto e può essere revocato prima della scadenza.
4. Il server verifica la validità dell'autorizzazione per ogni operazione protetta. Le operazioni rilevanti alimentano il registro di audit.

```mermaid
flowchart LR
  A[Richiesta motivata] --> B{Decisione del responsabile}
  B -->|Rifiuta| C[Richiesta chiusa]
  B -->|Approva| D[Accesso a tempo]
  D --> E[Scadenza o revoca]
```

## Cosa documenta il progetto
Requisiti, ruoli e permessi, ciclo di vita delle autorizzazioni e strategia di verifica. I casi prioritari coprono auto-approvazione, accesso fuori ambito, scadenza, revoca e integrità del registro.

## Stato
**Progetto di design, non un servizio attivo.** Qui è pubblicata la presentazione del lavoro, non un'app eseguibile. Il prossimo passo possibile è un MVP con richieste, approvazione, revoca e test automatici. Nessun risultato simulato è presentato come collaudo eseguito.
