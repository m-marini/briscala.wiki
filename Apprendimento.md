Apprendimento
==============

Il ciclo di apprendimento consiste nella generazione di partite applicando una strategia
`PI` che viene modificata ad ogni iterazione.

        (PI(t+1), s(t+1)) = Apprendimento(PI(t), s(t) = PI(t) (s(t))

Se lo stato `s(t+1)` è uno stato finale allora si ripete con un'altra partita.

La strategia `PI` e formata dalle funzioni `V(s)`, `Q(s, a)`, dai vettori di eleggibilità
`Ev` ed `EQ`.

Ignoriamo gli stati dove c'è una sola possibile azione, sono gli stati dell'ultima mano.



