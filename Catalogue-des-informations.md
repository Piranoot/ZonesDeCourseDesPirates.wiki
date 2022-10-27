# Objets avec propriétés

Personnes
----------

  * Noms
  * date de naissance
  * date de décès
  * Nationalité
 
Navire Pirate
----------
  * Nom du navire
  * Date de transformation en navire pirate

Ville
----------
  * Nationalité
  * Date de fondation

Route Maritime
----------
  * Nationalité
  * Type de bien transporté fréquemment

Région géographique
----------
  * Continent ou mer
  

# Relations entre objets

* Personnes a pour rôle Capitaine par rapport à Navire Pirate
  * Date de prise de commandement
  * Date de fin de commandement


* Personnes a pour rôle Membre d'équipage par rapport à Navire Pirate
  * Date d'entrée dans la piraterie
  
* Navire Pirate pille Ville

* Navire Pirate pille Route Maritime

* Ville se trouve dans Région Géographique


* Route Maritime se trouve dans Région Géographique


* Route Maritime relie Région Géographique à Région Géographique