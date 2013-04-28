04 Le Coeur du système

J'avais pensé au départ à un système qui s'installerait sur la box de la maison, j'avais vu qu'il était possible de hacker une neufbox, j'étais partie sur une architecture orientée objet, puis orientée services, mais après plusieurs lectures la tendance serait d'utiliser un système multi-agents (sma, mas(en anglais), et même hmas !). 

# Mais qu'est-ce que c'est ?

Un système multi-agents est constitué d'agents autonomes [http://fr.wikipedia.org/wiki/Syst%C3%A8me_multi-agents](http://fr.wikipedia.org/wiki/Syst%C3%A8me_multi-agents)

voir de [holons](http://fr.wikipedia.org/wiki/Holon_(philosophie)#Holons_dans_les_syst.C3.A8mes_multi-agents)

Après m'être penché sur Madkit ou sur [Spade (système multi-agent sous python)](https://github.com/javipalanca/spade) qui fournit une interface web,  ou d'autres solutions multi-agents sous Ruby, je suis tombé il y a peu sur le [Janus, un système HMAS](http://www.janus-project.org/Home). Dans Janus les agents peuvent être constitués d'autres agents, comme un robot modulaire peut-être composé de plusieurs modules.

Pour développer le système, la référence devient alors l'architecture [Aspecs](http://www.aspecs.org/Home)

avec [Aspecs: an Agent-Oriented Software Process for Engineering Complex Systems - How to Design Agent Societies Under a Holonic Perspective](http://www.aspecs.org/images/Jaamas10.pdf)

J'ai donc testé Janus, j'en ai profité pour le tester sur [Heroku](https://www.heroku.com/)

Ca donne pour l'instant une petite appli qui crée deux agents et le affiche dans une page web [http://acrange.herokuapp.com/hello](http://acrange.herokuapp.com/hello), en effectuant le lancement de ces agents dans la page du serveur [Jetty](http://fr.wikipedia.org/wiki/Jetty). ( un squelette Jetty est fourni avec Heroku)

j'ai également testé avec Play !, (un autre squelette fourni avec Heroku) mais pour l'instant, c'est pas concluant, Jetty semble à la première approche statique, alors que [Play!](http://www.playframework.com/) semble offrir d'autre possibilités . 
Ce serveur Jetty (ou Play!) serait une interface de plus pour gérer le système.

# Mais ça le dilemne de la poule et de l'oeuf : 
est-ce le serveur qui gère le système ?  ou un agent du système qui gère le serveur???
Selon la philisophie de Janus, des agents-boundary (limites) pourraient faire l'interface entre le site web et les autres agents


# Janus et Android
Il semblerait que l'on puisse embarquer des agents Janus sur Android. ça c'est bien !!!

--> Approfondir l'outil Janus




[Retour à l'accueil du wiki](https://github.com/scenaristeur/brange/wiki)