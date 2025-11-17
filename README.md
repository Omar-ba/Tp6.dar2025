# TP 6 : Activité 6-1 - Service de conversion de devise (RMI)

Ce projet est une application Java client/serveur simple utilisant **RMI (Remote Method Invocation)** pour un service de conversion de devises.



##  Objectif de l'application
L'application permet à un client d'invoquer une méthode à distance sur un serveur pour convertir un montant (supposé en euros) en dinar

##  Structure du projet
Le dépôt contient deux projets Java distincts :

1.  **`RMIConversion_Server`** 
    * `rmiService.IConversion` : L'interface distante définissant la méthode `convertirMontant(double mt)`.
    * `rmiService.ConversionImpl` : L'implémentation concrète de l'interface `IConversion`.
    * `rmiServer.ConversionServer` : La classe principale du serveur qui crée une instance du service et la publie dans l'annuaire RMI (RMIRegistry)

2.  **`RMIConversion_Client`** 
    * `rmiClient.ConversionClient` : La classe principale du client qui recherche la référence de l'objet distant dans l'annuaire RMI  et invoque sa méthode `convertirMontant()`

##  Technologies utilisées
* Java (JDK 1.8+) 
* Java RMI
* Eclipse 
* Git / GitHub 

##  Comment exécuter
1.  Lancez le `rmiregistry` (ou laissez le serveur le démarrer s'il est configuré pour ).
2.  Exécutez la classe `ConversionServer` du projet `RMIConversion_Server`.
3.  Exécutez la classe `ConversionClient` du projet `RMIConversion_Client`.
4.  Le client affichera le résultat de la conversion dans la console.

##  Auteur
* **[Omar Ben Ayed]**
* **[lsi3/1.2]**
