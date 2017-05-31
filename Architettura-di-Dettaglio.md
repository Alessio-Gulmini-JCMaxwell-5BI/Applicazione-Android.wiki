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
Si accederà a questa schermata solamente nel caso in cui l'utente non fosse registrato. Tramite l'inserimento di Username desiderato, Password desiderata ed età. Cliccando sul bottone "register" i dati verranno salvati in un Database apposito dedicato ai dati degli Utenti.
Nel Database utilizzato ad ogni registrazione è assegnato un ID autoincrementale, ovvero che ad ogni registrazione aumenta il valore della chiave di 1, in modo che non possano esserci duplicati