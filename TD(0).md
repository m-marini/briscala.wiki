# TD(0)

In generale l'algoritmo TD(0) prevede l'aggiornamento delle funzioni di valore dello stato V(s) e Q(s,a) come segue:
```
V'(s) = V(s) + alpha * (R - V(s))
Q'(s,a) = Q(s,a) + alpha * (R - Q(s,a))
````
nel differenziale

```
d V(s) = alpha * (R - V(s))
d Q(s,a) = alpha * (R - Q(s,a))
```

Dove `R` e il ritorno aspetto alla fine dell'episodio (ricordiamo che il ritorno non è scontato ed è pari a uno se la partita viene vinta).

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
