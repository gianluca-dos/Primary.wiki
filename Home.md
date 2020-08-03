### Release details
| Number | Date | Name | Note| 
| ------ | ------ | ------ | ------ |
| 1.0169 | 2020-06-14 17:55:36 | Working Branch |  

<a name="objects"></a>
# Data Definitions
There are no Data elements defined for this project.<a name="users"></a>
# Users
| # | User | Aliases | Inheritance | Description| 
| ------ | ------ | ------ | ------ | ------ |
| 1 | Utente | uh | None | Example user who is not authenticated.| 

<a name="flows"></a>
# User Flows
## Group 1 Flussi OpenBdap
### UF 1.1 Ricerca da Home
#### Main Flow
| | | |
| ------ | ------ | ------ |
| Step 1 | Utente accede alla home del portale OpenBdap | |
| | | Displays [IF 1. Home](#104) |   
| Step 2 | Utente clicca sulla barra di ricerca nella header | |
| | System apre una modale che mostra la barra di ricerca e i filtri utilizzabili per la ricerca stessa | |
| | | Displays [IF 2. Cerca_1](#14) |   
| Step 3 | Utente dopo aver attivato dei filtri, inizia a digitare cosa vuole cercare | |
| | System mostra degli auto-complete suggeriti | |
| | | Displays [IF 3. Cerca_2](#18) |   
| Step 4 | Utente preme invio (o clicca sull'icona "lente d'ingrandimento"), oppure seleziona una delle voci suggerite | |
| | System porta l'utente alla pagina "risultati della ricerca". In alto mostra sempre il campo input già popolato con quello che si è cercato che si può utilizzare per una nuova ricerca.
I risultati delle ricerche vengono mostrati per tipologia | |
| | | Displays [IF 4. Risultati Ricerca](#100) |   
| Step 5 | Utente clicca su "vedi altri dati" | |
| | System porta l'utente ad una nuova schermata dove visualizza solo i risultati della categoria "dati" | |
| | | Displays [IF 5. Risultati Ricerca _ solo dati](#31) |   
| Step 6 | Utente l'utente seleziona un "dato" | |
| | System viene portato alla pagina "analizza" | |
| | | Displays [IF 6. ANALIZZA](#40) |   

#### Alternate flow A
| | | |
| ------ | ------ | ------ |
| Step 1 | Utente seleziona un articolo | |
| | System viene portato alla pagina dell'articolo | |
| | | Displays [IF 7. Articolo](#43) |   

#### Alternate flow B
| | | |
| ------ | ------ | ------ |
| Step 1 | Utente seleziona una infografica | |
| | | Displays [IF 8. ESPLORA](#46) |   

### UF 1.2 Esplora da home
#### Main Flow
| | | |
| ------ | ------ | ------ |
| Step 1 | Utente accede alla home del portale OpenBdap | |
| | | Displays [IF 1. Home](#104) |   
| Step 2 | Utente entra nell'area tematica " conti pubblici " | |
| | System porta l'utente alla pagina richiesta | |
| | | Displays [IF 9. Home_AT](#54) |   
| Step 3 | Utente clicca sul menu fixed la voce "esplora i dati" sulla call-to-action "esplora i dati" | |
| | System porta l'utente alla pagina corrispondente | |
| | | Displays [IF 8. ESPLORA](#46) |   

### UF 1.3 Vai ai DatiOpen da home
#### Main Flow
| | | |
| ------ | ------ | ------ |
| Step 1 | Utente accede alla home del portale OpenBdap | |
| | | Displays [IF 1. Home](#104) |   
| Step 2 | Utente entra nell'area tematica " conti pubblici " | |
| | System porta l'utente alla pagina richiesta | |
| | | Displays [IF 9. Home_AT](#54) |   
| Step 4 | Utente clicca sul banner "vai ai dati open" | |
| | | Displays [IF 10. Dati Open](#97) |   

<a name="rules"></a>

# Rules
There are no Business Rules defined for this project.<a name="forms"></a>
# Forms
There are no Forms defined for this project.
<a name="ifaces"></a>
# Wireframes
<a name="104"></a>
## IF 1. Home
##### Description
<h2><strong>Novità:</strong></h2>
<ul>
  <li><strong>Campo ricerca in header</strong></li>
  <li><strong>Pulsanti per accedere alle sezioni più evidenti</strong></li>
  <li><strong>Approfondimenti nei box dei "macro temi"</strong></li>
</ul>
<p><br>
</p>
<p><br></p>
![IF 1. Home](https://www.primary.app/app/release/getImage/image/4353_5eda6f3fd40c17.63439184.png/ext/5ed7c1bbc5750 "Home")

Used: 1.1 Ricerca da Home

Used: 1.2 Esplora da home

Used: 1.3 Vai ai DatiOpen da home
<a name="14"></a>
## IF 2. Cerca_1
##### Description
<h2><strong>Novità:</strong></h2>
<ul>
  <li><strong>Filtri in colonna per tipologia, tag, tipo di ricerca</strong></li>
</ul>
![IF 2. Cerca_1](https://www.primary.app/app/release/getImage/image/4353_5ed7c6808d26f4.73364780.png/ext/5ed7c1bbc5750 "Cerca_1")

Used: 1.1 Ricerca da Home
<a name="18"></a>
## IF 3. Cerca_2
![IF 3. Cerca_2](https://www.primary.app/app/release/getImage/image/4353_5ed7c6a199fc75.83344548.png/ext/5ed7c1bbc5750 "Cerca_2")

Used: 1.1 Ricerca da Home
<a name="100"></a>
## IF 4. Risultati Ricerca
##### Description
<h2><strong>Novità:</strong></h2>
<ul>
  <li><strong>Campo ricerca già popolato che permette di fare nuove ricerche</strong></li>
  <li><strong>Filtri utilizzati per la ricerca sempre visibili sulla sinistra</strong></li>
  <li><strong>Possibilità di ordinare i risultati per "più recenti" , "più pertinenti", ecc.</strong></li>
  <li><strong>Possibilità di vedere i risultati raggruppati per tipologia o come elenco non raggruppato</strong></li>
  <li><strong>Risultati presentati per tipologia</strong></li>
</ul>
![IF 4. Risultati Ricerca](https://www.primary.app/app/release/getImage/image/4353_5eda1f8deee4c9.24058722.png/ext/5ed7c1bbc5750 "Risultati Ricerca")

Used: 1.1 Ricerca da Home
<a name="31"></a>
## IF 5. Risultati Ricerca _ solo dati
##### Description
<h2><br></h2>
![IF 5. Risultati Ricerca _ solo dati](https://www.primary.app/app/release/getImage/image/4353_5ed7ca8ce6d5b5.55232055.png/ext/5ed7c1bbc5750 "Risultati Ricerca _ solo dati")

Used: 1.1 Ricerca da Home
<a name="40"></a>
## IF 6. ANALIZZA
##### Description
<h2><strong>Novità:</strong></h2>
<ul>
  <li><strong>Evidenziazione dei raggruppamenti dei dati e dei correlati corrispondenti</strong></li>
  <li><strong>Aggiunti di elementi correlati (Faq, altri dati, ecc..)</strong></li>
</ul>
![IF 6. ANALIZZA](https://www.primary.app/app/release/getImage/image/4353_5ed7cb8d316551.75995206.png/ext/5ed7c1bbc5750 "ANALIZZA")

Used: 1.1 Ricerca da Home
<a name="43"></a>
## IF 7. Articolo
##### Description
<h2><strong>Novità:</strong></h2>
<ul>
  <li><strong>Faq in side bar</strong></li>
  <li><strong>Elementi correlati in fondo alla pagina (TAG,&nbsp; articoli correlati, infografiche correlate, ecc.)</strong></li>
</ul>
![IF 7. Articolo](https://www.primary.app/app/release/getImage/image/4353_5ed7cc5a325f26.95934279.png/ext/5ed7c1bbc5750 "Articolo")

Used: 1.1 Ricerca da Home
<a name="46"></a>
## IF 8. ESPLORA
##### Description
<h2><strong>Novità:</strong></h2>
<ul>
  <li><strong>Aggiunta di elementi correlati per ogni infografica</strong></li>
</ul>
![IF 8. ESPLORA](https://www.primary.app/app/release/getImage/image/4353_5ed7cc905181e3.90403434.png/ext/5ed7c1bbc5750 "ESPLORA")

Used: 1.1 Ricerca da Home

Used: 1.2 Esplora da home
<a name="54"></a>
## IF 9. Home_AT
##### Description
<h2><strong>Novità:</strong></h2>
<ul>
  <li><strong>Nuovo menu che permette all'utente di raggiungere velocemente le sezioni di approfondimento;</strong></li>
  <li><strong>Barra di ricerca già filtrata nel contesto in cui viene utilizzata</strong></li>
  <li><strong>CTA per andare direttamente ai Dati Open</strong></li>
</ul>
![IF 9. Home_AT](https://www.primary.app/app/release/getImage/image/4353_5ed7cde6c1c3d1.34172798.png/ext/5ed7c1bbc5750 "Home_AT")

Used: 1.2 Esplora da home

Used: 1.3 Vai ai DatiOpen da home
<a name="97"></a>
## IF 10. Dati Open
##### Description
<h2><strong>Novità:</strong></h2>
<ul>
  <li><strong>Evidenziazione dei raggruppamenti dei dati e dei correlati corrispondenti</strong></li>
  <li><strong>Aggiunti di elementi correlati (Faq, altri dati, ecc..)</strong></li>
</ul>

![](https://www.primary.app/app/release/getImage/image/4353_5eda1d2e673b18.78547475.png/ext/5ed7c1bbc5750)

![IF 10. Dati Open](![](https://www.primary.app/app/release/getImage/image/4353_5eda1d2e673b18.78547475.png/ext/5ed7c1bbc5750 "Dati Open"))

Used: 1.3 Vai ai DatiOpen da home