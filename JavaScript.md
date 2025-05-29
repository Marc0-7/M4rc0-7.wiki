# Variabili 

- Dichiarazione variabili (numeriche e stringhe)                                                         

    let n1 = 2;

    let messaggio = "daje";

    let n1 = 4, messaggio = "namocuu";

    - Assegnazione variabili

      n2 = 5;

      messaggio = "namocuu";

      n2 = 4, messaggio = "namocuu";

- Dichiarazione costanti

  const PIGRECO = 3.14;

- Commenti --> tutto ciò che sta dopo //

  //commento

# Tipi di dati

In JavaScript ci sono diversi tipi di dati tra cui:

- Numerici --> posso essere dichiarati si numeri interi che decimali

  let n1 = 3;
  
  let n2 = 4.34;

- Stringhe --> dichiarate con gli apici che possono essere singoli, doppi o inversi
  
  let messaggio1 = "Ciao";

  let messaggio2 = 'Ciao';
  
  let messaggio3 = `Ciao`;

- Booleani --> posso valere o "true" o "false"

  let verifica = true;
  
  let verifica2 = false;

- Il valore "null" --> in JS "null" è una variabile a se stessa che se usata da in uscita valori come "Unknown"

  let valore = null;

- Il valore "undefined" --> "undefined" è una variabile a se stessa come "null" che da in uscita "undefined" in casi come:
  
  - non assegnazione di valori
    
    let n1;
 
    alert(n1);     //undefined in uscita

  - si potrebbe anche assegnare come valore
    
    let n1 = undefined;

- Oggetti e simboli

### L'operatore typeof      
Da in ritorno il tipo del valore che gli viene fornito, ad esempio:

  typeof undefined // "undefined"

  typeof 0 // "number"

  typeof true // "boolean"

  typeof "foo" // "string"

  typeof Symbol("id") // "symbol"

  typeof Math // "object"

  typeof null // "object"

  typeof alert // "function"

# Interazioni (alert prompt, confirm)

## Alert
Funzione che mostra un messaggio contenente quello che sta all'interno delle parentesi finché non si preme "OK"

  - alert("Ciao");  //mostra ciao

## Prompt
Funzione che mostra il messaggio dato in input (e un valore di partenza opzionale) finché non si da un valore in input.

Il valore può essere salvato in una variabile.

  - let eta = prompt(quanti anni hai?, 20);
    alert(eta);

## Confirm
Funzione che mostra il messaggio dato in input finché non si decide di premere "OK" (true) o "cancel" (false).

Il valore booleano può essere salvato in una variabile.

  - let boss = confirm(sei nboss?);
    alert(boss);

  