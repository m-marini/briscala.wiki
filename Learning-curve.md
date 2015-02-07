# Curva di apprendimento

La curva di apprendimento rappresenta la funzione di errore dei test per numero di campioni del training
set.  
Normalmente l'errore di apprendimento aumenta con il numero di campioni in quanto l'ipotesi non si
adatta più alla complessità.

L'errore sul training set è la media di degli errori su n-partite usate per allenare la rete neurale.
L'algoritmo di apprendimento ha un aggiornamento stocastico quindi la rete viene modificata ad ogni partita,
di conseguenza l'errore deve essere calcolato dopo l'aggiornamento.

Insieme alla funzione di errore del training set si misura la funzione di errore sul test set.
Normalmente l'errore nel test set tende a diminuire con il numero di campioni usati nel training set
in quanto l'ipotesi tende ad adattarsi ad un numero maggiore di campioni.

L'errore sul test set è la media degli errori su m-partite usate per misurare  la rete neurale.

La misura dei due errori danno un'indicazione delle prestazioni dell'ipotesi:

* se i due errori sono molto diversi tra loro siamo in una situazione di eccessivo adattamento
 (high fittinng)
* se i due errori sono simili l'ipotesi è troppo semplice e non si adatta ulteriormente alla complessità 
  (high bias)

L'applicazione di apprendimento calcola la funzione di errore del training set e del test set.

