# Note d'installation
Avant toute chose, le logiciel n'intègre pas encore la possibilité de créer des ports midi virtuels pour assurer la communication. Il faudra donc en créer vous même, pas de panique j'explique comment faire cela simplement.
Il s'agit d'une application portable, pas besoin de l'installer, juste de lancer l'exécutable depuis n'importe quelle support (clé usb, disque dur, etc...). Attention cependant, su windows, tous les fichiers joint à côté de l'exècutable (dll et compagnie) sont nécessaire au bon fonctionnement du programme.

## Sur Windows
Téléchargez ensuite le programme de Tobias Erichsen, [loopMIDI](http://www.tobias-erichsen.de/software/loopmidi.html), pour créer des ports midi virtuels.

## Sur Mac OS
Lancez la configuration Audio et Midi et activez le gestionnaire IAC qui permet de créer des ports midi virtuels.

## Configuration
Dans les deux cas, créez deux ports virtuels et nommez les comme bon vous semble : 
+ Le premier servira à envoyer les informations de la DAW vers OSC
+ Le second recevoir les informations de l'OSC et les transmettre à la DAW

Configurez alors votre DAW comme s'il y avait une surface Mackie Control de branchée à votre ordinateur et utilisez simplement les ports virtuels nouvellement créés (OSC->DAW en entrée, DAW->OSC en sortie)

Lancez OscMackieControl, configurez les ports midi correspondant : **/!\ à l'inverse de la DAW, en entrée DAW->OSC et en sortie OSC->DAW /!\**, Configurez l'IP et les ports d'entrée/sortie pour l'OSC.

C'est pret, votre DAW communique sur le réseau via le protocole OSC.