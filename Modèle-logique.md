# Table Person

person(pk_person,PERSON_NOM,PERSON_BIRTH_DATE,PERSON_ENTREE_DANS_LA_PIRATERIE_DATE,PERSONE_DEATH_DATE)

# Table Alias

alias(pk_alias, ALIAS_AUTRES_NOMS,fk_person)

## Table Est originaire

estoriginaire(pk_estoriginaire,fk_person,fk_nation)

# Table Capitaine

capitaine(pk_capitaine,CAPITAINE_PROMOTION_DATE,CAPITAINE_DEFINITION,fk_person)

# Table Membre d'équipage

membredequipage(pk_membredequipage,MEMBREDEQUIPAGE_SEVICE_DEBUT_DATE,MEMBREDEQUIPAGE_SERVICE_FIN_DATE,MEMBREDEQUIPAGE_DEFINITION,fk_person)

## Table Commande

commande(pk_commande,fk_capitaine,fk_navirepirate)

## Table Compose

compose(pk_compose,fk_membredequipage,fk_equipage)

# Table Equipage

equipage(pk_equipage,EQUIPAGE_DISSOLUTION_DATE,EQUIPAGE_DEFINITION)

## Table Opère

opere(pk_opere,fk_equipage,fk_navirepirate)

# Table Navire Pirate

navirepirate(pk_navirepirate,NAVIREPIRATE_NOM,NAVIREPIRATE_FIN_DE_SERVICE_DATE)

## Table Pille

pille(pk_pille,fk_navirepirate,fk_zonedecourse)

# Table Zone de course

zonedecourse(pk_zonedecourse,ZONEDECOURSE_MER_NOM,ZONEDECOURSE_TYPE_DE_COMMERCE)

## Table Controle

controle(pk_controle,fk_zonedecourse,fk_nation)

# Table Nation

nation(pk_nation,NATION_NOM)