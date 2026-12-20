# Punto Lavoro – demo

**Prova la demo:** https://antonio-soldano.github.io/punto-lavoro-demo/

Punto Lavoro è una piattaforma web per la ricerca di lavoro in cui agenti AI raccolgono gli annunci, li valutano rispetto ai criteri della persona e scartano quelli poco affidabili o doppi. L'utente vede solo gli annunci rimasti, decide a quali candidarsi, segue le candidature inviate e riceve proposte di modifica del CV: le decisioni restano sue.

Questa è la **versione dimostrativa**: una sola pagina, senza accesso e senza server. Tutti i dati sono inventati e nessuna azione esce dal browser: la ricerca non contatta siti, non si inviano candidature e non si carica nessun file.

## Che cosa si vede

Il menù segue i passi di chi cerca lavoro: **1 Cerca lavoro · 2 Il tuo CV · 3 Candidature**.

- **Cerca lavoro**: i criteri di ricerca (posizioni, regioni e città, contratto, RAL minima) e i nuovi annunci che hanno passato i controlli. Per ogni annuncio, **«Prepara la candidatura»** apre tre passi: adatta il CV a questa offerta, candidati tu sul sito dell'azienda, segna la candidatura come inviata. Oppure scarti l'annuncio.
- **Il tuo CV**: il CV di base e la sua revisione per l'offerta scelta, con le sole domande che quell'annuncio pone e le modifiche proposte, da accettare o rifiutare. Il riquadro **«Caratteristiche essenziali del CV»** segnala ciò che manca (per esempio la foto o il telefono) e propone le aggiunte, così il CV di esempio diventa completo. L'**anteprima del CV** mostra il foglio A4 con le sole modifiche e aggiunte accettate, e in fondo al foglio la frase del consenso al trattamento dei dati personali. Nella demo il caricamento è disattivato, i campi da scrivere sono bloccati, «Salva in PDF» è spento e si lavora su un CV di esempio, di una persona inventata.
- **Candidature**: il riepilogo delle candidature inviate, in corso e chiuse, con il CV inviato, lo stato (in attesa di risposta, colloquio, offerta, rifiutata) e il prossimo passo. Per una candidatura di esempio c'è **«Preparati al colloquio»**: domande probabili ricavate dall'annuncio, punti del CV da saper raccontare e requisiti che il CV non copre. È un esempio scritto a mano: nel sito vero lo preparerà un modello in locale.

Il sito non invia candidature e non chiede l'accesso ad altri account.

## Come è costruita

La versione completa, privata e in prova con utenti invitati, ha:
- parte server in Python;
- accesso su invito con ruoli amministratore e utente, e codice a tempo dal telefono;
- rete privata;
- **valutazione degli annunci con LangGraph e Transformers**: un modello di somiglianza multilingue, che gira in locale, confronta ogni annuncio con i criteri della persona. Nel dubbio il voto non supera il 4 e dice perché; un annuncio con segnali d'allarme resta da parte finché una persona non lo controlla;
- **pipeline CI/CD su GitHub Actions**: una modifica viene accettata solo se tutti i controlli sono verdi (versioni e impronte dei pacchetti, ricerca di dati personali e di segreti, prove automatiche e prove d'attacco).

Queste parti stanno nella versione privata: la demo mostra l'interfaccia con dati di esempio.

Ogni modifica passa da prove automatiche, prove nel browser e prove d'attacco. Il progetto ha un'analisi del rischio basata su un framework di minacce e controlli.

Il progetto è sviluppato in vibe coding, cioè con programmazione assistita dall'IA (Claude Code).

## Che cosa manca ancora, e arriverà

Sono progettate o in costruzione nella versione privata, e arrivano nell'ordine del Piano di rilascio qui sotto, ognuna dopo prove automatiche e prove d'attacco superate:

- **Il CV salvato nell'account**: si carica una volta e non a ogni accesso. Ogni versione modificata si salva e si scarica in PDF, con l'anteprima che la demo mostra già; ogni candidatura ricorda quale versione del CV è stata inviata a quell'azienda.
- **Le scelte salvate**: criteri, posizioni e candidature restano da un accesso all'altro, anche da un altro dispositivo.
- **Domande sul CV vero**: ricavate dal CV caricato e dalle posizioni scelte, solo dove un annuncio chiede qualcosa che il CV non chiarisce.
- **Posizioni proposte dal CV**: il sito ne suggerisce alcune a partire dal CV, e la persona le conferma o le corregge.
- **Un secondo lettore degli annunci**: un modello generativo in locale e gratuito rilegge ogni annuncio per intero e segnala le richieste sospette. Può solo mettere da parte un annuncio: a rilasciarlo è sempre una persona.
- **Preparazione al colloquio per ogni candidatura**: domande probabili per l'annuncio scelto, scritte da un modello in locale (nella demo c'è un solo esempio, scritto a mano), e competenze che mancano più spesso negli annunci della persona.
- **I tuoi dati**: scaricarli tutti e cancellare l'account con un tasto; i dati di chi non entra da 12 mesi si cancellano, con un avviso un mese prima.
- **Copia in rete cifrata**: i dati si cifrano sul computer prima di uscire, con un ripristino provato.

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
