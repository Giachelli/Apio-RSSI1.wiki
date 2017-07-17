# Introduzione:
Apio Rssi è un progetto che sfrutta la tecnologia Apio per il calcolo del Rssi.
 # Cosa è Apio:
Apio è una startup italiana che si occupa di Internet of Things. Nata nell'estate del 2014 per mano di 4 giovani studenti di Ingegneria Informatica e dell'Automazione, oggi vanta di grande fama nel settore dell' IoT, più in generale digitale, Italiano ed Europeo.
Apio è un’azienda di Pescara nata tre anni fa che opera nel settore dell’IoT (Internet of Things). 
Il loro prodotto si basa su un sistema operativo web (WebOS) che permette, tramite lo sviluppo di Applicazioni (che girano in un Apio Gateway(locale) o in Cloud(online)), di far comunicare tra loro più oggetti.
 # Come ho sviluppato il mio progetto?
Per realizzare il mio progetto ho utilizzato alcuni prodotti hardware che è possibile acquistare dall’Apio Store:

* Apio Gateway
* Apio General
* Apio Dongle

 # Apio Gateway
Apio Getaway realizza una rete centralizzata, grazie alla versione locale di ApioOS, dove sono installati i vari driver che permettono la comunicazione con svariati dispositivi EnOcean, Zwave e Apio.
E’ stato creato per superare i limiti imposti dal gran numero di protocolli perché riesce a centralizzare le informazioni di diversi dispositivi e fare delle automazioni attraverso una comunicazione multi-protocollo.
![](https://camo.githubusercontent.com/882e948fab66cb8bacc6010a7f984e5b9f8384eb/687474703a2f2f7777772e6170696f2e63632f696d616765732f6769746875625f77696b692f6c61796f7574325f676174657761792e706e67) 
 # Apio Dongle
Apio Dongle  è un microcontrollore progettato per essere il coordinatore di una rete Apio Mesh. Viene consegnato come un dongle USB con il firmware pre-installato che permette la creazione, il controllo e il mantenimento della rete.
![](https://www.apio.cc/images/stories/virtuemart/product/nuovo_dongle18.png)
Specifiche tecniche:

![](https://github.com/Giachelli/Apio-RSSI1/blob/master/img/Schermata%202017-07-13%20alle%2018.08.29.jpg)

 
 # Apio General
Apio General è una scheda elettronica con un canale di comunicazione wireless integrato e diversi pin di I/O, interamente programmabile attraverso l'IDE Arduino.
![](https://www.apio.cc/images/generalFrontRetroVertical_senza_sfondo.png)
 
Specifiche tecniche:

![](https://github.com/Giachelli/Apio-RSSI1/blob/master/img/ApioGeneral.jpg)
 

Dopo aver mostrato tecnicamente questi oggetti, passiamo a come li ho utilizzati nel mio progetto.

Mi sono fornito di un Apio Gateway, un Apio Dongle e dieci Apio General divisi in:
- quattro da attaccare a delle porte
- sei da tenere in movimento.
