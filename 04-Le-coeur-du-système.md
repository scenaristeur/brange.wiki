04 Le Coeur du système

J'avais pensé au départ à un système qui s'installerait sur la box de la maison, j'avais vu qu'il était possible de hacker une neufbox, j'étais parti sur une architecture orientée objet, puis orientée services, mais après plusieurs lectures la tendance serait d'utiliser un système multi-agents (sma, mas(en anglais), et même hmas !). 

# Mais qu'est-ce que c'est ?

Un système multi-agents est constitué d'agents autonomes [http://fr.wikipedia.org/wiki/Syst%C3%A8me_multi-agents](http://fr.wikipedia.org/wiki/Syst%C3%A8me_multi-agents)

voir de [holons](http://fr.wikipedia.org/wiki/Holon_(philosophie)#Holons_dans_les_syst.C3.A8mes_multi-agents)

Après m'être penché sur Madkit ou sur [Spade (système multi-agent sous python)](https://github.com/javipalanca/spade) qui fournit une interface web,  ou d'autres solutions multi-agents sous Ruby, je suis tombé il y a peu sur le [Janus, un système HMAS](http://www.janus-project.org/Home). Dans Janus les agents peuvent être constitués d'autres agents, comme un robot modulaire peut-être composé de plusieurs modules.

Pour développer le système, la référence devient alors l'architecture [Aspecs](http://www.aspecs.org/Home)

avec [Aspecs: an Agent-Oriented Software Process for Engineering Complex Systems - How to Design Agent Societies Under a Holonic Perspective](http://www.aspecs.org/images/Jaamas10.pdf)

J'ai donc testé Janus, j'en ai profité pour le tester sur [Heroku](https://www.heroku.com/)

Ca donne pour l'instant une petite appli qui crée deux agents et les affiche dans une page web [http://acrange.herokuapp.com/hel
lo](http://acrange.herokuapp.com/hello), en effectuant le lanmet de ces agents dans la page du serveur [Jet
ty](http://fr.wikipedia.org/wiki/Jetty). ( un squelette Jetty est fourni avec Heroku)

j'ai également testé avec Play !, (un autre squelette fourni avec Heroku) mais pour l'instant, c'est pas concluant, Jetty semble à la première approche statique, alors que [Play!](http://www.playframework.com/) semble offrir d'autre possibilités . 
Ce serveur Jetty (ou Play!) serait une interface de plus pour gérer le système.

# Mais ça c'est le dilemne de la poule et de l'oeuf : 
est-ce le serveur qui gère le système ?  ou un agent du système qui gère le serveur???
Selon la philisophie de Janus, des agents-boundary (limites) pourraient faire l'interface entre le site web et les autres agents


# Janus et Android
Il semblerait que l'on puisse embarquer des agents Janus sur Android. ça c'est bien !!!

--> Approfondir l'outil Janus 
j'ai testé un agent janus sur Android ça passe . voir [Test Janus Android](https://github.com/scenaristeur/brange/tree/master/test%20janus%20android) 

Mais  j'ai des soucis  pour activer le reseau : D'après le [tutoriel Janus](http://www.janus-project.org/Networking#OSGi_applications) pour activer le réseau, il faut rajouter une ligne contenant NetworkingKernelAgentFactory... A suivre dans [https://github.com/scenaristeur/brange/wiki/05-Utilisation-de-Janus](https://github.com/scenaristeur/brange/wiki/05-Utilisation-de-Janus) 

# Qu'est-ce qu'un MAS ou système multi-agent ?

D'après le document [Object-Oriented Simulator of Multi-Agent System for Temporally Rich  Domains ](http://bib.irb.hr/datoteka/123775.OOSMASTRD.pdf) un MAS peut être défini ainsi : 

MAS=(E, O, A, R, Op, LoU), (voir Ferber J. Multi-Agent Systems: An 
introduction to Distributed Artificial 
Intelligence, Adison-Wesley, 1999 )

where E is an environment, i.e. space which 
has a volume. In our experimental 
environment, E is a dynamical scene – a space 
with defined metrics. By knowing physical 
characteristics of objects (velocity, 
acceleration), and because of metric space, a 
temporal component can be assigned to each 
action. O is a set of objects situated in E. The 
objects are movable and/or stationary and they 
can be perceived by agents. A is an assembly 
of agents. Agents may be represented as 
specific objects (A⊆O) representing active 
entities with or without sensors. R is a set of
temporal and some spatial relations among 
objects and agents. Op is a set of operations of 
agents, such as: perceiving, transforming and 
manipulation of objects. LoU is a set of, socalled, laws of the universe, which are 
common for the environment E.

[Utilisation de Janus](https://github.com/scenaristeur/brange/wiki/05-Utilisation-de-Janus)