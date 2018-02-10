TUTORIAL MODELLAZIONE VASCA:
1- Dopo aver importato l'immagine della vasca ho creato un parallelepipedo delle dimensioni della base e l'ho trasformato in EDIT POLY;
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/1%20ex3.png)

2- Per realizzare la vasca ho utilizzato molto l'impostazione BORDER dopo aver eliminato le facce laterali del parallelepipedo;
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/2%20ex3.png)

3- Selezionando BORDER usando i comandi SWIFT-comando muovi e SWIFT-comando scala, ho andato a ricreare il profilo laterale della vasca.
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/3%20ex3.png)

4- Dopo di che con il comando CAP ho chiuso l'ultimo border;
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/4%20ex3.png)

5- Ho ripetuto lo stesso procedimento anche sul lato corto;
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/5%20ex3.png)

6- Così ho poi controllato con la vista dall'alto se le pareti della vasca rispettano il profilo dell'immagine;
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/6%20ex3.png)

7- Poi ho eliminato tutte le facce laterali e con il comando BRIDGE(edges) ho unito tutti gli spigoli esterni tranne quello più interno perchè se no si sarebbe creata una faccia triangolare. Così ho aggiunto un LOOP con SWIFT LOOP e poi selezionando il BORRDER ho usato il comando CAP e ho creato la faccia mancante che non è più un triangolo ma un quadrilatero perchè con il nuovo LOOP si è aggiunto un vertice.
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/7%20ex3.png)

8- A questo punto ho spostato i vertici del nuovo LOOP per riprodurre l'angolo della vasca
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/8%20ex3.png)

9- Ho ripetuto i passaggi 7/8 anche per gli spigoli interni della vasca;
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/9%20ex3.png)

10- Poi usando i VERTICI con gli SNAP ho unito la parete interna ed esterna e col comando WELD ho unito i vertici.
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/10%20ex3.png)

11- A questo punto ho aggiunto 2 LOOP per creare 1/4 di vasca e sono andato ad eliminare le superfici in più;
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/11.png)
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/12.png)

12- Dopo di che con il comando MIRROR ho creato metà vasca e hai vertici sull'asse di simmetria ho applicato il comando WELD per unirli;
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/13.png)

13- Poi ho ripetuto il passaggio 12 su metà vasca e cosi ho ottenuto la vasca completa,
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/14.png)

14- Successivamente per creare lo scarico e il rubinetto ho aggiunto dei loop per creare un reticolo che mi permettesse di attaccarci un ottagono; dopo aver eliminato la faccia dell'ottagono, con l'impostazione BORDER  e i soliti comandi SWIFT-MUOVI e SWIFT-SCALA ho creato il rubinetto e il pomello dello scarico;
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/15.png)
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/16.png)
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/17.png)
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/18.png)
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/19.png)

15- Infine ho aggiunto dei LOOP di supporto e ho applicato il TURBOSMOOTH.
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/20.png)
![](https://github.com/Francescovergni/labmod17_ex3/blob/master/img/tutorial/21.png)