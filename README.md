# Punto Lavoro – demo

**Prova la demo:** https://antonio-soldano.github.io/punto-lavoro-demo/

Punto Lavoro è una piattaforma web per la ricerca di lavoro in cui agenti AI raccolgono gli annunci, li valutano rispetto ai criteri della persona e scartano quelli poco affidabili o doppi. L'utente vede solo gli annunci rimasti, decide a quali candidarsi, segue le candidature inviate e riceve proposte di modifica del CV: le decisioni restano sue.

Questa è la **versione dimostrativa**: una sola pagina, senza accesso e senza server. Tutti i dati sono inventati e nessuna azione esce dal browser: la ricerca non contatta siti, non si inviano candidature e non si carica nessun file.

## Che cosa si vede

- **Ufficio**: i criteri di ricerca (posizioni, regioni e città, contratto, RAL minima), i numeri della ricerca e i nuovi annunci che hanno passato i controlli. Da qui decidi: ti candidi tu, sul sito dell'azienda, e segni la candidatura come inviata; oppure scarti l'annuncio.
- **Candidature**: le candidature inviate, con lo stato di ognuna, gli esiti e la scheda dell'azienda.
- **Profilo**: il CV, le domande sui punti che il CV non chiarisce e le modifiche proposte per ogni offerta, da accettare o rifiutare. Nella demo il caricamento è disattivato e si lavora su un CV di esempio.

Il sito non invia candidature e non chiede l'accesso ad altri account.

## Come è costruita

La versione completa, privata e in prova con utenti invitati, ha:
- parte server in Python;
- accesso su invito con ruoli amministratore e utente, e codice a tempo dal telefono;
- rete privata.

Ogni modifica passa da prove automatiche, prove nel browser e prove d'attacco. Il progetto ha un'analisi del rischio basata su un framework di minacce e controlli.

Il progetto è sviluppato in vibe coding, cioè con programmazione assistita dall'IA (Claude Code).

## Piano di rilascio

Le fasi sono in ordine. Si passa alla successiva solo dopo prove automatiche e prove d'attacco superate, con l'analisi del rischio aggiornata e la possibilità di tornare indietro.

1. **Pronti a invitare**: sito attivo sulla rete privata, primi accessi di prova, verifica che gli invitati raggiungano solo il sito.
2. **Demo pubblica**: questa pagina.
3. **Prova con utenti invitati**: un piccolo gruppo usa la versione simulata, prova in anteprima le funzioni nuove e segnala difetti e idee.
4. **Ricerca di annunci reali, senza CV**: annunci presi da fonti ufficiali, cioè raccoglitori di annunci e piattaforme di selezione che offrono un accesso per i programmi. Niente raccolta automatica dai siti che la vietano. Il sito usa un solo account per fonte e ogni persona può fare una ricerca al giorno. Ogni annuncio porta il nome della fonte e rimanda al suo sito per leggere tutto e candidarsi.
5. **Più ricerche al giorno**: quando gli utenti crescono, chiedere alle fonti un limite più alto. Il sito non toglie visite alle fonti: porta le persone sul loro sito, ed è un progetto per sviluppare competenze.
6. **Caricamento del CV**: con consenso esplicito, cancellazione su richiesta e controllo dei file caricati.
7. **Revisione del CV caricato**: l'agente fa domande dove il CV ha lacune e propone le modifiche; l'utente decide.
8. **Apertura fuori dalla rete privata**: solo dopo che le fasi precedenti hanno superato tutte le verifiche.

## Note

Il carattere IBM Plex Sans è incluso nella pagina ed è distribuito con licenza SIL Open Font License 1.1.
