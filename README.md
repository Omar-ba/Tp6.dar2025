# TP 6 : Activité 6-1 - Service de conversion de devise (RMI)

Ce projet est une application Java client/serveur simple utilisant **RMI (Remote Method Invocation)** pour un service de conversion de devises.

##  Contexte
[cite_start]Ce travail pratique a été réalisé dans le cadre du module **Développement d'applications réparties** [cite: 224] [cite_start]pour le niveau LSI 3[cite: 228]. [cite_start]L'objectif principal est de mettre en œuvre une communication client/serveur via RMI[cite: 234].

##  Objectif de l'application
[cite_start]L'application permet à un client d'invoquer une méthode à distance sur un serveur pour convertir un montant (supposé en euros) en dinar[cite: 254, 255].

##  Structure du projet
Le dépôt contient deux projets Java distincts :

1.  [cite_start]**`RMIConversion_Server`** [cite: 263]
    * [cite_start]`rmiService.IConversion` : L'interface distante définissant la méthode `convertirMontant(double mt)`[cite: 264, 266].
    * [cite_start]`rmiService.ConversionImpl` : L'implémentation concrète de l'interface `IConversion`[cite: 268].
    * [cite_start]`rmiServer.ConversionServer` : La classe principale du serveur qui crée une instance du service et la publie dans l'annuaire RMI (RMIRegistry)[cite: 269, 272, 274].

2.  [cite_start]**`RMIConversion_Client`** [cite: 276]
    * [cite_start]`rmiClient.ConversionClient` : La classe principale du client qui recherche la référence de l'objet distant dans l'annuaire RMI [cite: 289, 292] [cite_start]et invoque sa méthode `convertirMontant()`[cite: 293].

##  Technologies utilisées
* [cite_start]Java (JDK 1.8+) [cite: 237]
* Java RMI
* [cite_start]Eclipse (ou IDE similaire) [cite: 238]
* [cite_start]Git / GitHub [cite: 239]

##  Comment exécuter
1.  [cite_start]Lancez le `rmiregistry` (ou laissez le serveur le démarrer s'il est configuré pour [cite: 272]).
2.  [cite_start]Exécutez la classe `ConversionServer` du projet `RMIConversion_Server`[cite: 295].
3.  [cite_start]Exécutez la classe `ConversionClient` du projet `RMIConversion_Client`[cite: 295].
4.  Le client affichera le résultat de la conversion dans la console.

##  Auteur
* **[Omar Ben Ayed]**
* **[lsi3/1.2]**
