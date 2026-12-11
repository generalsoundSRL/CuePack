# Storico modifiche CuePack Manager

## 2026-12-11
- **Preparazione Eventi, barra EVIDENZIATO**: aggiunta la voce **TOTALE** (Kit + Acc. + Sfusi). I conteggi esistenti erano già corretti (`PrepMaterialView.tsx`).
- **Righe cancellate che ricomparivano** (caso: pedane Mammut, evento E80 Natale 2026):
  - Causa: `reconcileZones` univa le liste. Se una riga era presente nella copia locale di un tablet o di un'altra sessione di Crea Eventi ma non più sul server, veniva considerata "nuova" e riscritta alla prima spunta o modifica. Il set `deletedComponentIds` valeva solo per la sessione che aveva cancellato.
  - Fix: ogni sessione ricorda gli ID (zone, reparti, righe) già visti sul server (`knownRemoteIds`, `rememberRemoteIds`). Se una riga già vista sparisce dal server, è stata cancellata da un altro utente e non viene più riscritta. Le righe nuove locali e quelle ripristinate (undo, ripristino dopo sostituzione) restano tali grazie a `forgetLocallyAddedIds`.
  - Spunte e stato di magazzino: logica invariata.
  - Test di regressione: **Test 14** in `scripts/test_sync_reconciler.mjs`.
  - Limite noto: un tablet offline che riscrive al ritorno della connessione può ancora sovrascrivere, perché l'evento è salvato come documento unico (vedi la scelta del nuovo database).
- Backup del codice prima della modifica: branch git `backup/pre-2026-12-11`.
