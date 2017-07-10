Comme mentionné précedemment, Janus de 
[http://www.janus-project.org/](http://www.janus-project.org/) (version testée) devenu depuis 
[http://janusproject.io/](http://www.janusproject.io/)  ensuite 
[http://www.sarl.io/](http://www.sarl.io/)
 devrait pouvoir nous permettre de concevoir un système multi-agents. 

Je n'en suis encore qu'à la découverte de cet outil, mais il semble plein de bonnes surprises.
déjà testé :
* un système d'agent sur PC windows, ( janus est développé en java)
* un agent embarqué dans un téléphone Android voir [test Janus Android](https://github.com/scenaristeur/brange/tree/master/test%20janus%20android)

Avec le système Janus on devrait être capable de concevoir un système de système multi-agents.
 Janus acceptant la connexion des agents à un autre Kernel que celui qui l'a créé.


Ainsi, je créé des agents sur mon PC et ils doivent pouvoir communiquer directement avec les agents situés sur mon téléphone, en fonction des organisations et rôles définis. Il est apparemment possible de définir des organisations inter-Kernel.

Problème lors des tests de Janus en réseau, il suffirait normalement d'activer le réseau en rajoutant la ligne "Kernels.setPreferredKernelFactory(new NetworkingKernelAgentFactory(null));", d'après ce qui est écrit dans le [tuto](http://www.janus-project.org/Networking), mais la classe "NetworkingKernelAgentFactory" semble ne pas exister.

Il faut maintenant que je décortique la démo [Janus Chat Android](https://bitbucket.org/janus/janus/src/5a9d1a8acab36490c630a419522c9de90914ba0b/janus/janus-demos/network-demos/janus-chat?at=master) pour voir comment utiliser le réseau.

[Voir le code source de Janus Project](https://bitbucket.org/janus/janus)


A voir, possibilité également d'utiliser des agents Scripted, qui executeraient d'autre code (python, ruby)
plus utilisation de [Janus p2p](https://bitbucket.org/lothiraldan/janus-p2p) avec [ZeroMQ](http://www.zeromq.org/) pour faciliter les communications

[Architecture SMA](https://github.com/scenaristeur/brange/wiki/06-Une-architecture-Sma-.-un-syst%C3%A8me-multi-agent)