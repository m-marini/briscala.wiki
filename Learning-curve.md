# Curva di apprendimento

La curva di apprendimento rappresenta la funzione di errore dei test per numero di campioni del training
set.  
Normalmente l'errore di apprendimento aumenta con il numero di campioni in quanto l'ipotesi non si
addatta più alla complessità.

Insieme alla funzione di errore dei test si misura la funzione di errore sul test set.
Normalmente l'errore nel test set tende a diminuire con il numero di campioni usati nel training set
in quanto l'ipotesi tende ad adattarsi ad un numero maggiore di campioni.

La misura dei due errori danno un'indicazione delle prestazioni dell'ipotesi:

* se i due errori sono molto diversi tra loro siamo in una situazione di eccessivo adattamento
 (high fittinng)
* se i due errori sono simili l'ipotesi è troppo semplice e non si adatta ulteriormente alla complessità 
  (high bias)

L'applicazione di apprendimento calcola la funzione di errore del training set e del test set.
