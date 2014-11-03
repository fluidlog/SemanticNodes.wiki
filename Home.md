# Welcome to the SemanticNodes wiki!

![Copie d'écran après quelques ajouts de noeuds](http://fluidlog.com/lesfaitsdesmots/loglink1.1/SemanticNodes.png)

# Introduction
Vidéo présentant le projet : http://www.dailymotion.com/video/x26nryc_semantic-nodes-intro_tech

# Installation
Créez un répertoire de votre choix dans votre serveur web : 
cd test

Récupérez l'application avec : 
git clone https://github.com/fluidlog/SemanticNodes.git

Lancer l'application via l'url : 
http://localhost/test/SemanticNodes/lesfaitsdesmots/loglink1.1/index.html

Dans le menu du haut (à côté de "Semantic Nodes" en rouge), vous trouverez 2 boutons (0 et !) : 
* [0] Le premier en partant de la gauche : réinitialise le graphe
* [!] le deuxième rafraichit le graphe

Un couple de nœud apparaît lors de l'initialisation (premier bouton)

"Tirez" avec la souris sur un des nœuds pour en créer un autre, etc.
Il est aussi possible de relier 2 nœuds par un lien en lâchant le nœud au dessus d'un autre.

# Bugs connus
1. Il y a un bug dans a numérotation et les liaisons entre les nœuds lorsqu'on rafraîchit le nœud... (problème corrigé dans la prochaine version, venait de l'ordre des nœuds dans le tableau donné à D3js...)
1. Il peut y avoir des comportements bizarre sur certains navigateurs lorsqu'on l'utilise à distance...

# Architecture
Cette carto est réalisée en D3js d'après le modèle http://bl.ocks.org/benzguo/4370043

Le serveur est en PHP et utilise une version élaguée de ARC2 (bibliothèque SPARQL) modifié par la société Bordercloud : https://github.com/BorderCloud/SPARQL

Consulter le document d'architecture [ici](http://fluidlog.com/lesfaitsdesmots/loglink1.1/SchemaArchitectureSemanticNodes.pdf).

Note : Dans ce document, remplacez "loglink42" (ancien nom de l'application) par "loglink11".

