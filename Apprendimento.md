
# Apprendimento

Lo scopo della fase di apprendimento è quella di creare una nuova rete neurale
che implementa una strategia di gioco migliore imparando giocando nuove partite.

Il programma di apprendimento prende una rete neurale in ingresso, i parametri di
apprendimento e di regolarizzazione e produce ad ogni ciclo una nuova rete e gli indicatori
di monitoraggio.

Il ciclo di apprendimento consiste nella generazione di una partita applicando la strategia
implementata dalla rete iniziale (strategia applicata da tutti e due i giocatori).

Alla fine della partita si genera una nuova rete applicndo l'algoritmo di apprendimento
aggiornato con i dati della nuova partita e si calcolano gli indicatori di monitoraggio.

La nuova rete prodotta viene salvata su file mentre gli indicatori vengono usati per
generare i grafici di monitoraggio (learning curve, convergence curve, ...).

