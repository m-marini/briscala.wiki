# TD(0)

In generale l'algoritmo TD(0) prevede l'aggiornamento delle funzioni di valore dello stato V(s) e Q(s,a) in base all'errore come segue:
```
VErr(s) = R - V(s)
QErr(s,a) = R - Q(s,a)

d V(s) = alpha * VErr(s)
d Q(s,a) = alpha * QErr(s,a)
````
`R` è il ritorno aspettatoo dell'episodio (ricordiamo che il ritorno non è scontato ed è pari a uno se la partita viene vinta).
`alpha` è il coefficiente di apprendimento.

Nei caso della [[briscola|MDP]] abbiamo le due situazioni:

## Giocatore di prima mano

```
player            opposite
s(t) --> a(t) --> s(t+1)
```

Apprendimento
```
d V(s(t+1)) = alpha * (R - V(s(t+1)) )
```

## Giocatore di seconda mano

```
opposite              player
s(t-1) --> a(t-1) --> s(t) --> a(t)
```

Apprendimento
```
d Q(s(t), a(t)) = alpha * (R - Q(s(t), A(t)) )
```
