# Punto Lavoro – demo

**Prova la demo:** https://antonio-soldano.github.io/punto-lavoro-demo/

Punto Lavoro è una piattaforma web per la ricerca di lavoro in cui agenti AI raccolgono gli annunci, li valutano rispetto ai criteri della persona e scartano quelli poco affidabili o doppi. L'utente vede solo gli annunci rimasti, segue le proprie candidature e riceve proposte di modifica del CV: le decisioni restano sue.

Questa è la **versione dimostrativa**: una sola pagina, senza accesso e senza server. Tutti i dati sono inventati e nessuna azione esce dal browser: la ricerca non contatta siti, non si inviano candidature e non si carica nessun file.

## Che cosa si vede

- **Ufficio**: i criteri di ricerca (posizioni, zona, contratto, RAL minima), i numeri della ricerca, le offerte pronte e le decisioni che spettano a te.
- **Revisione CV**: le modifiche proposte dall'agente, da accettare o scartare.
- **Candidature**: lo stato di ogni candidatura e la scheda dell'azienda.
- **Profilo**: l'accesso dimostrativo, con un profilo di esempio.

## Come è costruita

La versione completa, privata e in prova con utenti invitati, ha:
- parte server in Python;
- accesso su invito con ruoli amministratore e utente, e codice a tempo dal telefono;
- rete privata.

Ogni modifica passa da prove automatiche, prove nel browser e prove d'attacco. Il progetto ha un'analisi del rischio basata su un framework di minacce e controlli.

Il progetto è sviluppato in vibe coding, cioè con programmazione assistita dall'IA (Claude Code).

## Roadmap

Le fasi sono in ordine. Si passa alla successiva solo dopo prove automatiche e prove d'attacco superate, con l'analisi del rischio aggiornata e la possibilità di tornare indietro.

1. **Pronti a invitare**: sito attivo sulla rete privata, primi accessi di prova, verifica che gli invitati raggiungano solo il sito.
2. **Demo pubblica**: questa pagina.
3. **Prova con utenti invitati**: un piccolo gruppo usa la versione simulata e segnala difetti e idee.
4. **Ricerca di annunci reali, senza CV**: annunci presi da fonti ufficiali, cioè raccoglitori di annunci e piattaforme di selezione che offrono un accesso per i programmi. Niente raccolta automatica dai siti che la vietano. Il sito usa un solo account per fonte e ogni persona può fare una ricerca al giorno. Ogni annuncio porta il nome della fonte e rimanda al suo sito per leggere tutto e candidarsi.
5. **Più ricerche al giorno**: quando gli utenti crescono, chiedere alle fonti un limite più alto. Il sito non toglie visite alle fonti: porta le persone sul loro sito, ed è un progetto per sviluppare competenze.
6. **Caricamento del CV**: con consenso esplicito, cancellazione su richiesta e controllo dei file caricati.
7. **Revisione del CV**: l'agente propone le modifiche, l'utente decide.
8. **Apertura fuori dalla rete privata**: solo dopo che le fasi precedenti hanno superato tutte le verifiche.

## Note

Il carattere IBM Plex Sans è incluso nella pagina ed è distribuito con licenza SIL Open Font License 1.1.
