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

Nei casi specifici vedi [[MDP|MDP]] abbiamo i seguenti casi: