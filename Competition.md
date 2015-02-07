# Competizione

Nella fase iniziale che avviene una sola volta, vengono generate le reti casuali che
formeranno l'intera popolazione.

## Ciclo di selezione

Il ciclo di selezione si ripete per un numero indefinito di volte con l'obiettivo di affinare
le strategie di gioco e selezionare le migliori.
Ogni ciclo è composto dalle seguenti fasi.

## Accoppiamento

Dapprima ogni rete viene accoppiata con un'altra rete in modo casuale.


## Allenamento

Ogni coppia di reti gioca un determinato numero di partite con la propria antagonista
affinando le rispettive strategie (training).


## Valutazione

Una volta effettuata la fase di allenamento si passa alla vase di valutazione.
Le reti giocano un determinato numero di partite senza modificare la strategia
e si raccolgono i risultati delle partite vinte da ogni una.

## Selezione

La popolazione viene quindi ordinata in base ai risultati della fase di valutazione e una
determinata porzione `n` di popolazione che ha raggiunto il punteggio minore viene sostituita
con le prime `n` reti migliori.
Poi con una determinata probabilità `P(mutazione)` l'ultima rete viene sostituita con una
nuova rete generta casualmente.

Il ciclo di selezione a questo punto si ripete.
