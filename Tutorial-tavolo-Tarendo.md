# Tutorial Ex2
## L'elemento d'arredo da realizzare è un tavolo Ikea, del quale ho modellato i componenti. 
Ho iniziato dai pezzi più semplici, come il ripiano e le gambe.
### Appoggio e gambe
Parto dal creare un box sul quale dispongo dei loop accostati agli spigoli affinché i bordi rimangano affilati anche applicando turbosmooth. 
Altri loop servono invece ad avere un numero comodo di edges per creare i buchi su queste superfici. 
![](https://github.com/DarioScarselli/labmod17_ex2/blob/master/img/tutorial/pianotavolo%20e%20orizzontali/topologiapianotavolo.JPG)
![](https://github.com/DarioScarselli/labmod17_ex2/blob/master/img/tutorial/pianotavolo%20e%20orizzontali/geopoly.JPG)
al quadrilatero selezionato verrà applicato Geo Poly, comando che lo trasforma in un ottagono regolare per poi essere approssimato a cerchio (foro). 
### Incastro gambe-sostegni
Una forma simmetrica rispetto a un piano, nei fatti si tratta di un componente metallico con un foro in mezzo che unisce la gamba alle staffe del tavolo. Per realizzarlo ho ragionato su una forma di base estrusa in altezza.
![](https://github.com/DarioScarselli/labmod17_ex2/blob/master/img/tutorial/incastro/preestrusione.JPG)
Come si vede, i vertici li ho inseriti prima in piano per poi estrudere ed ottenere degli edges di supporto.
![](https://github.com/DarioScarselli/labmod17_ex2/blob/master/img/tutorial/incastro/estrusionepezzo.JPG)
Il buco nel mezzo dell'oggetto l'ho ottenuto sempre a partire da un ottagono. Una volta disegnato l'ottagono fronte e retro, ad entrambi faccio un inset che ha valore di loop di supporto, dopodiché rimuovo le facce ottagonali e le collego con bridge usando come modificatore "Borders".
![](https://github.com/DarioScarselli/labmod17_ex2/blob/master/img/tutorial/incastro/struttura%20base.JPG)
Per la chiusura della parte sopra e sotto ho adottato un sistema un po' macchinoso e migliorabile per ottenere solo quadrilateri.
### Profilo metallico
Questo pezzo ha richiesto più passaggi degli altri. Sono partito da un box, aperto in cima e in fondo. Come per la gamba e il ripiano necessitava di support edges ma non troppo ravvicinate sugli spigoli. Infatti la forma esterna risulta smussata. 