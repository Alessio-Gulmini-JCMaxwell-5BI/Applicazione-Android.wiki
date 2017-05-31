L'applicazione sarà composta principalmente da:
- 4 schermate (realizzate e codificate su Android Studio):
* Login
* Registrazione
* Area utente
* Lista di film visualizzabile

E da dei Database che gestiscono:
* I dati degli utenti
* I dati relativi alla lista dei film


## Login
Questa schermata permetterà all'utente di loggarsi all'interno dell'app, utilizzando uno Username e una Password. Nel caso egli non fosse già registrato potrà servirsi del bottone "Register here" che lo porterà alla schermata di registrazione, se invece fosse già registrato deve semplicemente inserire (come detto sopra) Username e Password e cliccare il bottone "login". 

## Registrazione
Si accederà a questa schermata solamente nel caso in cui l'utente non fosse registrato. Tramite l'inserimento di Username desiderato, Password desiderata ed Età. Cliccando sul bottone "register" i dati verranno salvati in un Database apposito dedicato ai dati degli Utenti.
Nel Database utilizzato ad ogni registrazione è assegnato un ID autoincrementale, ovvero che ad ogni registrazione aumenta il valore della chiave di 1, in modo che non possano esserci duplicati.

Finita la registrazione (se necessaria) ed effettuato il Login, restano due schermate fra le quali si potrà saltare a piacimento.

## Schermata Utente
All'interno di questa schermata saranno visibili i dati utente pubblici (Username, Età) e la relativa lista di film personale, ovvero quelli salvati dall'utente. Qua la lista si potrà dividere in diversi modi, a piacimento dell'utente. Fra le diverse modalità presenti ci sono:
* Film da vedere
* Film già visti con relativo voto
* Film già visti con relativo voto ordinati in ordine dal più grande

## Schermata lista film
Su questa schermata sarà visualizzabile la lista completa di film situata all'interno dell'apposito Database. I film sono ordinati alfabeticamente e selezionandone uno comparirà una mini schermata che ci chiederà se vogliamo salvarlo/votarlo. 