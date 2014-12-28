### TD Learning

Con la rete neurale selezionate applicare gli algoritmi di TD-learning
 (Sarsa - Q-Learning)
per miglirare l'efficacia della rete.


### Funzione di valore di stato-azione `Q(s, a)`

La funzione `Q(s, a)` indica la probabilità di vincita se nello stato
`s` si effettua l'azione `a` (giocata).
La stratega migliore di gioco sarà quindi quella di giocare l'azione
con maggior valore di `Q(s, a)`.

        a = a' | max Q(s, a'), per ogni a' ammesso in s

Il giocatore che ha la mano sa già quale sarà lo stato sucessivo (carta giocata + turno all'avversario).
In questo caso possiamo usare gli afterstate e quindi la policy sarà
quella di valutare il valore degli afterstate e non di `Q(S, a)`

Gli stati finali dove i giocatori hanno una sola carta da giocare non c'è
alcuna scelta da fare per cui possiamo ingnorarli considerando solo lo stato
finale di gioco come afterstate dell'ultima scelta fatta.

        S(m)	                         = AS(m) per il giocatore a
        S(m-1, giocatore ? con 1 carta)  = ignorato
        S(m-2, giocatore ? con 1 carta)  = ignorato
        S(m-3, giocatore b con 2 carte, nessuna carta in tavola)

Per stati dove il giocatore è di prima mano (non c'è nessuna carta in tavola)
lo stato sucessivo è determinato esclusivamente dall'azione giocata e quindi
possiamo usare lo stato sucessivo come after state:

        S(m, giocatore a con più di una carta, carta in tavola) = AS(m) per il giocatore b
        S(m-1, giocatore b con più di una carta, nessuna carta in tavola)

Per stati dove il giocatore risponde (c'è una carta in tavola)
lo stato sucessivo è determinato dall'azione giocata e dalle carte pescate

        S(m, giocatore a con più di una carta, carta in tavola) = Q(S(m), A(m)) per il giocatore a

Come si vede gli stati dove il giocatore è di prima mano non contribuiscono alla
definizione della policy.


