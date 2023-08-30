# Objets avec propriétés

Person
----------
  * noms : le nom utilisé par les listes des sources pour désigner l'individu en question
  * date de naissance : date de naissance précise (quand disponible) ou approximative de l'individu
  * date d'entrée dans la piraterie : date précise (quand disponible) ou approximative à laquelle l'individu est devenu un pirate, c'est à dire, la date à laquelle l'individu est devenu un hors-la-loi

  * date de décès : date précise (quand disponible) ou approximative à laquelle l'individu est vraisemblablement décédé selon les sources du projet

Person désigne les individus formant la liste des pirates utilisée pour ce projet. Les individus formant la liste ont pour point commun d'êtres lié à la piraterie entre le 14ème et le 19ème siècle. Cependant ce que le terme "pirate" désigne varie selon les auteurs des sources indiquant que ces individus sont des pirates. Ainsi des corsaires légitimement pourvu de lettres de marques les autorisant à pratiquer la course au nom du nation étaient souvent considéré comme étant des pirates au yeux des nations étant victimes de ces corsaires. La distinction entre corsaires et pirates étant assez floue et changeante ce projet ne la prend pas en compte et considère comme pirate tous les individus présents dans les listes des sources.

Alias
----------
  * autres noms : ensemble noms, surnoms et pseudonymes utilisés pour se référer à l'individu

Navire Pirate
----------
  * nom du navire : nom désignant un navire connu ayant appartenu à l'individu
  * date de fin de service : date précise (quand disponible) ou approximative à laquelle le navire à cesser d'être utilisé par le ou les individus concernés pour cause de naufrage, de vente, d'accident ou autre.

Capitaine
----------
  * date de promotion : date précise (quand disponible) ou approximative à laquelle un individu est devenu capitaine d'un navire, c'est à dire la date à laquelle un individu a pris ou a reçu le commandement d'au moins un navire
  * définition : petit résumé de la vie de l'individu lorsqu'il est devenu capitaine

Membre d'équipage
----------
  * Date de début de service : date précise (quand disponible) ou approximative à laquelle un individu est devenu membre de l'équipage d'un autre individu présent dans la liste des sources
  * Date de fin de service : date précise (quand disponible) ou approximative à laquelle un individu à cessé d'être membre de l'équipage d'un autre individu présent dans la liste des sources
  * définition : petit résumé de la vie de l'individu lorsqu'il est devenu membre de l'équipage d'un autre individu

Équipage
----------
  * Date de dissolution : date précise (quand disponible) ou approximative à laquelle un équipage d'un navire à changé de capitaine, à changer de navire, à été capturé ou à cesser ses activités de pirate.
  * définition : petit résumé indiquant sur quel navire l'équipage servait, sous quel capitaine et à quels faits marquant cet équipage a participé

Zone de course
----------
  * Mer : désigne la mer dans laquelle les navires des individus ont effectué des pillages
  * Type de commerce : désigne quels type de commerce et quels biens transit dans une mer étant la cible de pillages par les navires des individus

Nation
----------
  * Nom : désigne le nom d'une nation étant la nation d'origine d'un individu et/ou ayant des activités commerciales dans une mer étant victime de pillages par les individus

  

# Relations entre objets

* personne a pour rôle capitaine

* personne a pour rôle Membre d'équipage

* personne possède Alias

* personne est originaire de Nation

* capitaine commande navire pirate

* membre d'équipage compose équipage

* équipage opère navire pirate

* navire pirate pille zone de course

* nation contrôle zone de course


