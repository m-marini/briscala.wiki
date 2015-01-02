# TD(lambda)

>***
> Bozza
>***

In generale l'algoritmo TD(lambda) prevede l'aggiornamento delle funzioni di valore dello stato V(s) e Q(s,a) come segue:

```
V'(s) = V(s) + alpha * (R - V(s))
Q'(s,a) = Q(s,a) + alpha * (R - Q(s,a))
```

nel differenziale

```
d V(s) = alpha * (R - V(s))
d Q(s,a) = alpha * (R - Q(s,a))
```

Dove `R` è il ritorno aspettato (ricordiamo che il ritorno non è scontato ed è pari a uno se la partita viene vinta).

>***
> Note: i vettori di eleggibilità sono legati ai parametri W di configurazione della rete e agli
> stati e azioni visitati durante l'episodio.
> Venngono usati per aggiornare i pesi dei parametri d configurazione nella discesa del
> gradiente
>***

`EV` ed `EV` sono i vettori di eleggibilità della funzione di stato e di azione.

I vettori di eleggibilità vengono aggiornati ad ogni passo secondo lo schema

```
EV'(s) = lambda * EV(s) + 1, se s è stato visitato
EV'(s) = lambda * EV(s), se s non è stato visitato
EQ'(s,a) = lambda * EQ(s) + 1, se s è stato visitato
EQ'(s,a) = lambda * EQ(s), se s non è stato visitato
```

in diffrenziale
```
d EV'(s) = 1 - (1 - lambda) EV(s), se s non è stato visitato
d EV'(s) = - (1 - lambda) EV(s), se s non è stato visitato
d EQ'(s,a) = 1 - (1 - lambda) EQ(s,a), se s,a è stato visitato
d EQ'(s,a) = - (1 - lambda) EQ(s,a), se s,a non è stato visitato
```
