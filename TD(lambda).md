# TD(lambda)

Definiamo `R(n)(t)` il ritorno aspettato a n-step come segue:
```
R(n)(t) = Sum_i gamma^i r(t+i) + gamma^n V(s(t+1) ), i = 0 ... n - 1
```
Con questa definizione possiamo calcolare `R(Lambda)` il ritorno aspettato lambda come segue:
```
R(lambda)(t) = (1 - lambda) Sum_i lambda^(n-1) R(i)(t), i = 0 ... T
```
`T` è l'ultimo step dell'episodio.

In generale l'algoritmo TD(lambda) prevede l'aggiornamento delle funzioni di valore dello stato V(s) e Q(s,a) come segue:

```
d V(s(t)) = alpha (R(lambda)(t) - V(s(t)) )
d Q(s(t), a(t)) = alpha (R(lambda)(t) - Q(s(t), a(t)) )
```

## Discesa del gradiente

Nel caso le funzioni di stato e azione siano funzioni approssimate con parametri `Theta`:
```
V(s) = V(VTheta)(s)
Q(s, a) = V(QTheta)(s, a)
```

L'ottimizzazione avviene con il metodo della [discesa del gradiente](http://it.wikipedia.org/wiki/Discesa_del_gradiente).  
In tal caso l'operazione di apprendimento consiste nel modificare i parametri delle funzioni
in base all'errore:
```
d VTheta(s(t)) = alpha (R(lambda)(t) - V(s(t)) ) grad V(s(t)) / d VTheta
d QTheta(s(t), a(t)) = alpha (R(lambda)(t) - Q(s(t), a(t)) ) grad Q(s(t),a(t)) / d QTheta
```

L'algoritmo che usa la backward view è
```
d VTheta(s(t)) = alpha  VErr(s(s)) EV(t)
d QTheta(s(t), a(t)) = alpha  QErr(s(t), a(t)) EQ(t)

VErr(s(t)) = R(t) - V(s(t))
QErr(s(t), a(t)) = R(t) - Q(s(t), a(t))

d EV(t) = - EV(t) (1 - gamma lambda) + grad V(s(t)) / d VTheta
d EQ(t) = - EQ(t) (1 - gamma lambda) + grad Q(s(t)) / d QTheta

EV(1) = EQ(1) = 0
```

`EV` ed `EV` sono i vettori di eleggibilità della funzione di stato e di azione.

Per il caso della briscola abbiamo:

```
d EV(t) = - EV(t) (1 - lambda) + grad V(s(t)) / d VTheta
d EQ(t) = - EQ(t) (1 - lambda) + grad Q(s(t)) / d QTheta
```
