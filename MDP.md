# Briscola MDP

Il gioco della briscola è un processo a stati finiti.
Ogni partita inizia con un mazzo mescolato casualmente ma di cui il motore del gioco conosce lo stato.

Descriviamo il processo MDP del gioco della briscola.  
Si inizia dallo stato `s(1)` mano al giocatore 1 che gioca `a(1)` portando il gioco allo stato `s(2)`.  
Il giocatore 2 quindi risponde con l'azione `a(2)` portando il gioco allo stato `s(3)`.  
Il giocatore che ha la mano nello stato `s(3)` dipende dalle azioni `(a(1), a(2))`.  
La sequenza si ripete fino alla fine del gioco.

Notiamo che le ultime nelle ultime due mani i giocatori sono rimasti con una sola carta e quindi
hanno solo una possibile scelta e il risultato del gioco è ormai determinato.

## Rappresentazione dello stato secondo i giocatori

Gli stati del gioco `s(t)` qui descritti sono ben determinati in quanto rappresentano esattamente
lo stato delle singole carte e quindi l'evoluzione del gioco.
Nella valutazione però delle  strategie queste informazioni non sono disponibili ai giocatori che possono
conoscere solo le proprie carte, la carta di briscola, le carte già giocate e quella giocata dall'avversario nel caso di risposta alla giocata avversaria.

Per il giocatore che ha la mano di apertura `s(t), i = 1, 3, 4, 5, ...` lo stato di gioco successivo è
completamente determinato per il fatto che l'unico cambiamento è quello di avere due carte e una carta
in tavola.  
In questo caso è utile usare gli after-state `s(t+1)` per determinare la strategia di gioco.
Lo stato di gioco successivo ancora della propria mano può essere `s(t+2)` se vince la mano o `s(t+3)`
se perde la mano.
Gli stati di gioco sono determinati dalla carta pescata da mazzo e quindi possono esserci n combinazioni
determinate dal numero di carte nel mazzo più le carte dell'avversario.

Nel caso invece di giocatore di seconda mano lo stato di gioco successivo è determinato dalla carta pescata dal mazzo anche qui con n possibilità. Lo stato di gioco ancora della propria mano successivo
può essere `s(t+1)` se vince la mano o `s(t+2)` se perde la mano.

Abbiamo quindi 4 possibili sequenze:

## Giocatore di prima mano che vince la mano
```
player            opposite              player                opposite
s(t) --> a(t) --> s(t+1) --> a(t+1) --> s(t+2) --> a(t+2) --> s(t+3)
```

Il giocatore 1 sceglie l'azione `a(t)` che porta allo stato `s(t+1)` con
`V(s(t+1)) = max V(s')`

Le funzioni valutate sono `V(s(t+1))` e `V(s(t+3))`


## Giocatore di prima mano che perde la mano
```
player            opposite              opposite              player
s(t) --> a(t) --> s(t+1) --> a(t+1) --> s(t+2) --> a(t+2) --> s(t+3)
```

Il giocatore 1 sceglie l'azione `a(t)` che porta allo stato `s(t+1)` con
`V(s(t+1)) = max V(s')`

Le funzioni valutate sono `V(s(t+1))` e `Q(s(t+3),a')`


## Giocatore di seconda mano che vince la mano
```
opposite              player            player                opposite
s(t-1) --> a(t-1) --> s(t) --> a(t) --> s(t+1) --> a(t+1) --> s(t+2)
```

Il giocatore 1 sceglie l'azione `a(t)` che porta allo stato `s(t+1)` con
`Q(s(t),a(t))  = max Q(s,a')`

Le funzioni valutate sono `Q(s(t), a(t))` e `V(s(t+2))`

## Giocatore di seconda mano che perde la mano
```
opposite              player            opposite              player
s(t-1) --> a(t-1) --> s(t) --> a(t) --> s(t+1) --> a(t+1) --> s(t+2)
```

Il giocatore 1 sceglie l'azione `a(t)` che porta allo stato `s(t+1)` con
`Q(s(t),a(t))  = max Q(s,a')`

Le funzioni valutate sono `Q(s(t), a(t))` e `Q(s(t+2), a')`


## TD Learning



>***
>Nota:
>
>Con la rete neurale selezionate applicare gli algoritmi di TD-learning (Sarsa - Q-Learning)
>per migliorare l'efficacia della rete.
>***
