# Apprendimento

Lo scopo della fase di apprendimento è quella di creare una nuova rete neurale
che implementa una strategia di gioco migliore imparando giocando nuove partite.

Il programma di apprendimento prende una rete neurale in ingresso, i parametri di
apprendimento e di regolarizzazione e produce ad ogni ciclo una nuova rete e gli indicatori
di monitoraggio.

Il ciclo di apprendimento consiste nella generazione di una partita applicando la strategia
implementata dalla rete iniziale (strategia applicata da tutti e due i giocatori).

Alla fine della partita si genera una nuova rete applicando l'algoritmo di apprendimento
aggiornato con i dati della nuova partita e si calcolano gli indicatori di monitoraggio.

La nuova rete prodotta viene salvata su file mentre gli indicatori vengono usati per
generare i grafici di monitoraggio (learning curve, convergence curve, ...).


## Competizione di strategie

Possiamo usare due policy diverse per le strategie di gioco dei due giocatori.
In questo modo possiamo mettere a confronto due strategie diverse e tenere sempre la migliore.

Avremo quindi una strategia di riferimento `pi_ref` e una in addestramento `pi_t`. Quando la strategia in
addestramento risulta migliore di quella di riferimento sostituisce quella di riferimento.

L'iterazione generalizzata della strategia (GPI Generalized Policy Iteration) è quindi formata da
cicli con una fase di apprendimento dove una rete viene addestrata su un campione di partite
(training set), una fase di valutazione delle due strategie su un altro campione di partite
(validation set) ed infine una fase di selezione della rete migliore.

La strategia migliore viene selezionata prendendo quella con il numero maggiore di partite vinte
durante la fase di valutazione.

La strategia in addestramento è basata su un'algoritmo `epsilon`-_greedy_: con probabilità `epsilon`
viene scelta un'azione casuale) e con probabilità `1 - epsilon` si sceglie l'azione migliore.
Questo permette sia di esplorare nuove strategie che sfruttare comportamenti virtuosi appresi (exploration vs exploitation).

D'altra parte la strategia di riferimento invece non necessita di esplorare nuove possibilità,
quindi viene usato un algoritmo _greedy_, selezionando sempre l'azione migliore