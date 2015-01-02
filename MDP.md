# Briscola MDP

Il gioco della briscola può essere descritto come un processo a stati finiti.
Ogni partita inizia con un mazzo mescolato casualmente ma di cui il motore del gioco conosce lo stato.

Si inizia dallo stato `s(1)` mano al giocatore 1 che gioca `a(1)` portando il gioco allo stato `s(2)`.  
Il giocatore 2 quindi risponde con l'azione `a(2)` portando il gioco allo stato `s(3)`.  
Il giocatore che ha la mano nello stato `s(3)` dipende dalle azioni `(a(1), a(2))`.  
La sequenza si ripete fino alla fine alla giocata dell'ultima carta in mano ai giocatori, in tutto sono
40 passi di gioco (pari alle carte del mazzo).

Notiamo che le ultime nelle ultime due mani i giocatori sono rimasti con una sola carta e quindi
hanno solo una possibile scelta e il risultato del gioco è ormai determinato.

## Premi e ritorno aspettato

Ad ogni passo del processo viene dato un premio `r(t), nel caso della briscola corrisponde a 1 per il
passo finale `t = 40` se il giocatore vince.

Il ritorno aspettato del processo per un passo invece è la somma scontata dei premi sucessivi quindi:
```
R(t) = sum_i gamma^i R(i+t), i = 0 ... (40 - t)
```
Il coefficiente di sconto dei premi è `gamma`. Nel caso della briscola il processo è finito quindi il
ritorno aspettato non è scontato e `gamma=1`.
Il ritorno della briscola quindi 1 se il giocatore vince e 0 in tutti gli altri casi.


## Rappresentazione dello stato secondo i giocatori

Gli stati del gioco `s(t)` qui descritti sono ben determinati in quanto rappresentano esattamente
lo stato delle singole carte e quindi l'evoluzione del gioco.
Nella valutazione però delle strategie queste informazioni non sono disponibili ai giocatori che possono
conoscere solo le proprie carte, la carta di briscola, le carte già giocate e quella giocata
dall'avversario nel caso di risposta alla giocata avversaria.
Da parte del giocatore il gioco deve essere descritto quindi come un processo decisionale di Markov ([MDP](http://en.wikipedia.org/wiki/Markov_decision_process)).

Per il giocatore che ha la mano di apertura `s(t), i = 1, 3, 4, 5, ...` lo stato di gioco successivo è
completamente determinato per il fatto che l'unico cambiamento è quello di avere due carte e una carta
in tavola.  
In questo caso è utile usare gli after-state `s(t+1)` per determinare la strategia di gioco.
Lo stato di gioco successivo ancora della propria mano può essere `s(t+2)` se vince la mano o `s(t+3)`
se perde la mano.
Gli stati di gioco sono determinati dalla carta pescata da mazzo e quindi possono esserci n combinazioni
determinate dal numero di carte nel mazzo più le carte dell'avversario.

Nel caso invece di giocatore di seconda mano lo stato di gioco successivo è determinato dalla carta pescata
dal mazzo anche qui con n possibilità.
Lo stato di gioco ancora della propria mano successivo può essere `s(t+1)` se vince la mano o `s(t+2)`
se perde la mano.

Abbiamo quindi 4 possibili sequenze:

### Giocatore di prima mano che vince la mano
```
player            opposite              player                opposite
s(t) --> a(t) --> s(t+1) --> a(t+1) --> s(t+2) --> a(t+2) --> s(t+3)
```

Il giocatore sceglie l'azione `a(t)` che porta allo stato `s(t+1)` con
`V(s(t+1)) = max V(s')`


### Giocatore di prima mano che perde la mano
```
player            opposite              opposite              player
s(t) --> a(t) --> s(t+1) --> a(t+1) --> s(t+2) --> a(t+2) --> s(t+3)
```

Il giocatore sceglie l'azione `a(t)` che porta allo stato `s(t+1)` con
`V(s(t+1)) = max V(s')`


### Giocatore di seconda mano che vince la mano
```
opposite              player            player                opposite
s(t-1) --> a(t-1) --> s(t) --> a(t) --> s(t+1) --> a(t+1) --> s(t+2)
```

Il giocatore sceglie l'azione `a(t)` che porta allo stato `s(t+1)` con
`Q(s(t),a(t))  = max Q(s,a')`

### Giocatore di seconda mano che perde la mano
```
opposite              player            opposite              player
s(t-1) --> a(t-1) --> s(t) --> a(t) --> s(t+1) --> a(t+1) --> s(t+2)
```

Il giocatore sceglie l'azione `a(t)` che porta allo stato `s(t+1)` con
`Q(s(t),a(t))  = max Q(s,a')`
