
  
## Formattazione dei file PHP

### Codifica dei caratteri
I file devono essere salvati con la codifica Unicode (UTF-8). Il BOM (Byte Order Mark) non deve essere utilizzato. A differenza di UTF-16 e UTF-32, non esiste un ordine di byte da indicare in un file con codifica UTF-8 e il BOM (Byte Order Mark) può avere un effetto collaterale negativo nell'invio dell'output, impedendo all'applicazione di impostare le proprie intestazioni.

La codifica può essere dichiarata usando `declare(encoding = 'utf-8');` nella parte superiore del file.

### Tags del codice PHP
L'aggiunta di una riga vuota dopo il tag esteso `<?php` migliora la leggibilità del codice.

Il tag di chiusura PHP `?>` in un documento PHP é facoltativo per il parser PHP. Tuttavia, se utilizzato, qualsiasi spazio vuoto successivo al tag di chiusura, introdotto dallo sviluppatore, dall'utente o da un'applicazione FTP, può causare output indesiderati, errori PHP o, se questi ultimi vengono soppressi, pagine vuote. Per questo motivo, tutti i file PHP devono omettere il tag di chiusura PHP e terminare con una singola riga vuota.

L'uso del tag esteso `<?php echo` era richiesto nel caso in cui un server non avesse avuto `short_open_tag` abilitato. 
Oggi questa esigenza risulta superata dopo che `PHP 5.4` ha reso sempre disponibile l'uso del tag conciso `<?=` indipendentemente dalla direttiva INI `short_open_tag`.

### Indentazione
Usare solo gli spazi, e non mescolarli con la tabulazione, aiuta ad evitare problemi con diff, patch, cronologia e annotazioni. L'uso degli spazi rende anche facile inserire una sub-indentazione a grana fine per l'allineamento tra le righe.


### Lunghezza massima delle righe
Limitando la larghezza delle righe a 72 caratteri si migliora la leggibilità del codice.

Un limite di 72 caratteri rende necessario distribuire la logica o le espressioni complesse per funzione, nonché assegnare nomi più brevi e più espressivi a funzioni ed oggetti.

Limitando la larghezza della finestra dell'editor a 72 caratteri, è possibile avere diversi file aperti fianco a fianco e funziona bene quando si utilizzano gli strumenti di revisione del codice che presentano le due versioni nelle colonne adiacenti.

Il wrapping predefinito nella maggior parte degli strumenti interrompe la struttura visiva del codice, rendendolo più difficile da capire. Il limite è stato scelto per evitare il wrapping degli editor con la larghezza della finestra impostata su 80, anche se lo strumento posiziona un glifo marcatore nella colonna finale quando effettua il wrapping delle linee. Alcuni strumenti basati sul Web potrebbero non offrire affatto il ritorno a capo automatico della linea.

### Fine riga
La terminazione della riga segue la convenzione del file di testo Unix. I caratteri di avanzamento riga sono rappresentati come numero ordinale 10 oppure come numero esadecimale 0x0A.

Questo è più un problema per gli sviluppatori che lavorano in un ambiente Windows, ma in ogni caso assicurati che l'editor di testo sia configurato per salvare i file con interruzioni di riga Unix.

## Convenzione di denominazione
### Directories
### Files
### Costanti
### Variabili
### Funzioni
### Interfacce
### Classi astratte
### Classi
### Costanti di classe
### Proprietà
### Metodi
