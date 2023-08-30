
![Modèle conceptuel Piranoot](https://github.com/Piranoot/ZonesDeCourseDesPirates/assets/115357785/ec9606da-2024-4450-8c0f-5b4ba9594f0d)


# Les différentes tables composant la base de donnée

## Person

Cette table est composée du nom et des dates de naissance, d'entrée dans la piraterie et de décès. Je n'ai pas jugé pertinent de créer une table propre aux dates concernant les personnes d'une part car la vie des individus n'est pas en soi le coeur de ce travail et d'autre part car les dates de naissances ou de décès des pirates quand elles sont disponibles (ce qui est assez rare pour les dates de naissance) sont approximative (le siècle ou la décennie la plus proche dans la plupart des cas) voire sont contradictoires selon les sources. Dans la même idée j'ai décidé d'ajouter la date d'entrée dans la piraterie pour permettre de situer un peu mieux les individus dans le temps et contrer un peu le manque de d'informations dans certains cas.

## Alias

Les pirates ayant souvent un voire plusieurs surnoms ou noms d'emprunt j'ai pensé qu'il pouvait être utile de la table person à une table répertoriant les autres noms connus des individus.

## Capitaine

La plupart des pirates connus étaient capitaine d'un navire ou dirigeaient une petite flotte. Cette table liée à person et à navire pirate contient une petite description de la vie de l'individu concerné lorsqu'il était capitaine ainsi que la date à laquelle il est devenu capitaine lorsque celle-ci était disponible (ce qui est relativement rare) 

## Membre d'équipage

La plupart des pirates ne débutent pas leur carrière en tant que capitaine d'un navire, certains des pirates connus ne sont d'ailleurs jamais devenu capitaine et certains ont été membre de l'équipage d'autres capitaine pirates. Cette table liée à person et à Equipage contient les dates de début et de fin de service en tant que membre d'équipage d'un individu. Elle permet de désigner les pirates connus ayant été membre d'équipage d'autres pirates connus avant de devenir ou non capitaine à leur tour.

## Equipage

Cette table liée à Navire Pirate et à Membre d'équipage permet de regrouper les membres d'équipages ayant servi sur un même navire sous le commandement d'un même capitaine. Cette table contient aussi la date de dissolution de l'équipage permettant de mettre en évidence les mutinerie et les captures par les forces de l'ordre et dans de rares cas l'arrêt des activités de piraterie des individus formant l'équipage.

## Navire Pirate

Cette table comprend les noms et les dates de fin de services des navires connus utilisés par les pirates. Elle est liée à Equipage, à Capitaine et à zone de course et permet de mettre en évidence quels capitaines pirates dirigeaient quels navires et dans quels zone ils effectuaient leurs pillages.

## Zone de course

Cette table contient les noms des mers dans lesquelles les pirates opéraient ainsi que le type de commerce qui y transitait. Elle est lié à Nation et à Navire pirate afin de permettre de savoir quels nations effectuaient du commerce dans ces zones et quels pirates y organisaient des raids.

## Nation

Cette table est liée à Zone de course et à Person et contient les noms des différentes nations pertinente à ce projet. Elle permet d'identifier les nation d'origine des individus ainsi que les nations effectuant du commerce dans les zone de course des pirates.