# Linkare il file ad uno HTML
Ci sono diversi modi per farlo ma io preferisco linkarlo nel head usando il tag script e defer (carica dopo il file JS per evitare lag al caricamento della pagina)

> <script src="script.js" defer></script>

### L'uso di strict
Usando questa istruzione all'inizio del codice si disabilitano alcune caratteristiche di JS e si rende il codice più "moderno".

> 'use strict';

### I commenti
Qualsiasi cosa scritta dopo "//" sarà considerato commento in quella riga.

# Variabili 

- Dichiarazione variabili (numeriche e stringhe)                                                         

    let n1 = 2;

    let messaggio = "daje";

    let n1 = 4, messaggio = "namocuu";

    - Assegnazione variabili

      n2 = 5;

      messaggio = "namocuu";

      n2 = 4, messaggio = "namocuu";

    - È possibile dichiarare variabili usando "var" anche se non si usa più 

- Dichiarazione costanti

  const PIGRECO = 3.14;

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

  > typeof undefined // "undefined"

  > typeof 0 // "number"

  > typeof true // "boolean"

  > typeof "foo" // "string"

  > typeof Symbol("id") // "symbol"

  > typeof Math // "object"

  > typeof null // "object"

  > typeof alert // "function"

# Interazioni (alert prompt, confirm)

### Alert
Funzione che mostra un messaggio contenente quello che sta all'interno delle parentesi finché non si preme "OK"

  > alert("Ciao");  //mostra ciao

### Prompt
Funzione che mostra il messaggio dato in input (e un valore di partenza opzionale) finché non si da un valore in input.

Il valore può essere salvato in una variabile.

  > let eta = prompt(quanti anni hai?, 20);
    alert(eta);

### Confirm
Funzione che mostra il messaggio dato in input finché non si decide di premere "OK" (true) o "cancel" (false).

Il valore booleano può essere salvato in una variabile.

  > let boss = confirm(sei nboss?);
    alert(boss);

# Conversioni
Normalmente operazioni matematiche e funzioni convertono direttamente il valore dato per svolgere il loro compito.

Per esempio un operazione matematica converte automaticamente una stringa (per esempio "12"+"4") oppure la funzione alert quando deve stampare un valore lo converte in una stringa per visualizzarlo (per esempio alert("67")).

- Conversione in una stringa

  - let value = true;

    alert(typeof value); // booleano

    value = String(value); // ora il valore è una stringa "true"

    alert(typeof value); // stringa

- Conversione numerica

  - alert( "6" / "2" ); // 3, la stringa è convertita automaticamente in un numero

  - let str = "123";

    alert(typeof str); // stringa

    let num = Number(str); // diventa un numero 123

    alert(typeof num); // numero    

  - Ovviamente non funziona per tutte le stringhe

    let age = Number("Ciao");

    alert(age); // NaN

  - I valori booleani diventano 0 se false 1 se true

- Conversioni booleane

  Valori che sono intuitivamente nulli come NaN, unknown, 0, null, undefined o stringhe vuote sono automaticamente convertite come 0.
  Tutti gli altri valori vengono convertiti con 1.

# Operazioni matematiche

- Le operazioni matematiche in JS sono uguale a quelle che si imparano a scuola, ecco alcuni esempi:

  - let x = 1, y = 3;

    alert( y - x ); // 2, sottrazione

  - let x = 1;

    x = -x;

    alert( x ); // -1, negazione

### Operatori aritmetici
> Addizione, +

> Sottrazione, -

> Moltiplicazione, *

> Divisione, /

> Modulo, %

> Esponenziale, **

### Concatenazione di stringhe e operatore +
- Usando l'operatore + si possono concatenare stringhe.

  - let s = "my" + "string";

    alert(s); // mystring

- Se uno dei valori è una stringa l'altro viene convertito in stringa

  - alert( '1' + 2 ); // "12"

    alert( 2 + '1' ); // "21"

- L'operatora concatena e somma i valori uno dopo l'altro, questo può creare confusione

  - alert(2 + 2 + '1' ); // "41"

  - alert('1' + 2 + 2); // "122"

- Questo vale solo per l'operatore somma, tutto gli altri operatori convertono la stringa in numero

### Operatore + con numeri e non numeri
Normalmente se posto davanti a una variabile numerica non ha effetto ma se la variabile non è un numero esso verrà convertito automaticamente
  - let x = -3;
    alert(+x) // "-3" in uscita

  - let x = true;
    alert(x); // 1 in uscita

### Operatori di assegnazione

Gli operatori di assegnazione sono molto simili a quelli su c++:

> Assegnazione semplice, =

> Aggiunta di un valore, +=

> Sottrazione di un valore, -=

> Moltiplicazione per un valore, *=

> Divisione per un valore, /=

> Modulo di un valore, %=

> Incremento, ++

//ha altri utilizzi particolari che non considererò

> Decremento, --

//ha altri utilizzi particolari che non considererò

***

- Spesso anche gli operatori di assegnazione creano confusione ma capire come funziona è abbastanza semplice, ecco un paio di esempi:

  - let a = 1;

    let b = 2;

    let c = 3 - (a = b + 1); //viene eseguita prima l'assegnazione all'interno della parentesi

    alert( a ); // 3

    alert( c ); // 0

   - Le assegnazioni si possono anche concatenare anche se per una questione di leggibilità del codice si preferisce separare:

     let a, b, c;

     a = b = c = 2 + 2; // viene eseguito da destra verso sinistra, prima 2 + 2 = 4, poi c = 4, poi b = c che vale 4 e così via...

     alert( a ); // 4

     alert( b ); // 4
 
     alert( c ); // 4

# Operazioni di confronto
### Operatori di confronto
> Uguale, ==

> Uguale sia per valore che per tipo, ===

> Diverso, !=

> Diverso sia per valore che per tipo, !==

> Maggiore, >

> Minore, <

> Maggiore uguale, >=

> Minore uguale, <=

***

Il confronto con con valori di diverso tipo avviene perché i tipi vengono convertiti in numeri.

Per approfondimenti visitare:

> https://javascript.info/comparison#comparison-of-different-types

# Operatori logici
In JS gli operatori hanno un uso più ampio rispetto a c++ poiché possono essere usati in diversi contesti come assegnazioni, funzioni, condizioni, ecc...

### || (OR) 
Ritorna true se almeno un valore è positivo

  - esempio:

    alert( true || true );   // true

    alert( false || true );  // true

    alert( true || false );  // true

    alert( false || false ); // false

### && (AND) 
Ritorna true se tutti i valori sono positivi

  - esempio:
 
    alert( true && true );   // true

    alert( false && true );  // false

    alert( true && false );  // false 

    alert( false && false ); // false

### ! (NOT)
Ritorna il valore booleano opposto

  - esempio:

    alert( !true ); // false

    alert( !0 ); // true

# Altri operatori

Per maggiori approfondimenti visitare:

> https://javascript.info/nullish-coalescing-operator

# Costrutto di selezione "If"

In JS il costrutto è quasi identico a quello in c++
***
> If("condizione")

> {...}
***

- Ovviamente è possibile inserire "else" o "if-else" in base al tipo di problema

### Può essere usato "?" e ":" per abbreviare il cotrutto

let ora = 18;

let messaggio = (ora < 20) ? "Buonasera" : "Buongiorno";

# Costrutti "while", "do-while" e "for"
Questi tre costrutti servono per ripetere istruzioni quando necessario.

La costruzione è identica a quella in c++

***

> while(condizione)

> {...}

***

> do

> {...}

> while(condizione);

***

> for(variabile_di_partenza; condizione; incremento)

> {...}

*** 

- Si può fermare il ciclo prima usando l'istruzione:

  break;

- Si può skippare il contenuto successivo del costrutto usando l'istruzione:

  continue;

  permette di skippare il contenuto ripartendo da dove ci si è fermati nel ciclo

***
Per esempi visitare: 

> https://javascript.info/while-for

# Costrutto "switch"
Il costrutto switch è identico a quello in c++

***
> switch(x) 

> {

> case 1:
   
> {...; break;}

> case 2:

> {...; break;}

> default:
   
> {...}

> }
***
- come in c++ i case possono essere raggruppati

- il tipo delle variabili conta

# Le funzioni
Servono a richiamare gruppi di istruzioni da ripetere più volte nel programma
### Dichiarazione
Si dichiarano con "function" e nome della funzione seguiti da dai parametri tra parentesi e contenuto.

Possono essere dichiarate ovunque nel codice (tutte all'inizio, alla fine o in mezzo al codice in base a quando servono).

***
> function nome ()

> {...}
***

- Ogni variabile dichiarata dentro la funzione non può essere modificata fuori da essa.

- Variabili dichiarate fuori dalla funzione posso essere modificare all'interno di esse.

### I parametri

Si possono passare dati dentro una funzione usando all'interno dei parametri

***

> function showMessage(t1, t2) 

> { alert(t1 + ' ' + t2); }

> showMessage('Namo', 'cuuu'); // Namo cuuu

***

### Return

È possibile dare in ritorno un valore dalla funzione
***
> function sum(a, b)

> { return a + b; }

> let result = sum(1, 2);

> alert( result ); // 3
***
Una funzione con return vuoto o con nulla all'interno da in uscita "undefined"
***
> function doNothing() { /* nulla */ }

> alert( doNothing() === undefined ); // true
***
Una funzione può essere scritta sotto forma di espressione
***
> let sum = function(a, b) 

> {

>  let result = a + b;

>  return result;

> };
***
È possibile abbreviare una funzione usando una freccia "=>" se deve dare un valore in ritorno in modo immediato (ad esempio per espressioni matematiche).
***
> let sum = (a, b) => a + b;

> alert(sum(3, 2)); //5 
***
È possibile approfondire le funzioni su:

> https://javascript.info/function-expressions

> https://javascript.info/arrow-functions-basics

per una questione di una complessa leggibilità del codice preferisco saltare questi concetti sulle funzioni.

# Vettori
I vettori qui sono molto particolari rispetto a c++ perché in un solo vettore è possibile modificare la dimensione durante il corso del programma e contenere dati di diverso tipo (numeri interi, variabili booleane, funzioni, ecc...)

> let arr = [ 'Apple', 56, true, function() { alert('hello'); } ];

### Dichiarazione
I vettori si possono dichiara in due modi:

> let arr = new Array();

  - poco usato tranne nel caso si voglia dichiarare la dimensione dall'inizio

> let arr = [];

***

- Aggiungere ".at(n)" al vettore, con n >= 0, permette di accedere a uno degli elementi dell'array partendo da 0 mentre con n < 0 di accederà all'array partendo dalla posizione finale.

  - n >= 0
    
    > let x = [56, 43, 9];

    > x.at(1) //43 in uscita

  - n < 0
 
    > let x = [56, 43, 9];

    > x.at(-1) //9 in uscita

- Aggiungere ".length" al vettore da in ritorno la sua dimensione.
  
  La dimensione dell'array non può essere dichiarata poiché dipende da quanti elementi ha all'interno.
***

### Funzioni "pop"/"push" e "shift"/"unshift"
- La funzione "pop" rimuove l'ultimo elemento presente nel vettore

 > vett.pop()

- La funzione "push" aggiunge un elemento alla fine del vettore 

 > vett.push(3)

- La funzione "shift" rimuove il primo elemento del vettore facendo diventare il secondo il primo e così via

 > vett.shift()

- La funzione "unshift" aggiunge un elemento all'inizio del vettore facendo diventare il primo il secondo e così via

 > vett.unshift(3)

# Qualità del codice 
Per debug, stile e altro visitare:

> https://javascript.info/code-quality 