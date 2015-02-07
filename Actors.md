# Actors

L'implemetazione parallela della selezione avviene con gli Actors implementati in Akka.

## Playing Actor

Il Playing Actor ha il ruolo di implementare le fasi di allenamento e validazione delle coppie
di reti.

I messaggi processati dall'Actor sono:

### Partita di allenamento

Il messaggio contiene le due reti da allenare con i contatori delle partite vinte e il numero di
partite ancora da giocare.
L'Actor fa giocare una partita alle due reti e aggiorna le strategie delle reti.
Se il numero delle partite da giocare è zero genera un messaggio di inizio Validazione
altrimenti genera un messaggio di partita di allenamento con i nuovi dati.

### Partita di validazione

Il messaggio contiene le due reti da validare con i contatori delle partite vinte nella fase di alleamento,
le partite vinte nelle fasi di validazione precedenti e il numero di partite da giocare.
L'Actor fa giocare una partita alle due reti..
Se il numero delle partite da giocare è zero genera un messaggio di fine competizione verso l'actor
di selezione (parent) altrimenti genera un messaggio di partita di validazione con i nuovi dati.

## Selection Actor

Il Selection Actor ha il ruolo di coordinatore dei Playing Actor e delle fasi di selezione delle reti.

I messaggi processati dall'Actor sono:

### Fine Competizione

Il messaggio contiene le due reti in competizione e gli indicatori di competizione.

L'Actor accumula i dati ricevuti al proprio interno e nel caso abbia ricevuto i messaggi di fine competizione
da tutti i Playing Actors inizia la fase di selezione.

La fase di selezione produce la sintesi della fase di competizione segnalando con una callback i dati raccolti.
I dati raccolti sono i dati di prestazione delle utime `n` reti migliori.
Poi inizia una nuova sequenza di competizione e invia i messaggi iniziali di allenamento
ad ogni Playing Actor, mettendosi in attesa dei completamenti.

### Interruzione

Il messaggio di interruzione interrompe tutte le competizioni in atto e esegue lo shutdown dei Playing Actors
Chiudendo alla fine anche il Selection Actor.


