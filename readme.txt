------- Rendu CC3 : Fil rouge --------- 


--------- Membres du Groupe :

Nom et premon          Numéro étudiant

KONE SAYBOU            21911516
TOUKOUROU ZAKIATH      22412507


---------Mode d'emploi ------

- Ouvrir un terminal
- Se placer dans le dossier src/
- puis taper les commandes suivantes : 

----pour la compilation -----

    javac -d ../build -cp "../lib/*" modelling/*.java planning/*.java cp/*.java datamining/*.java blocksworld/*.java

---- pour éxécuter les classes éxécutables ------

    -- pour la demo de l'exercice 5 : 
    	java -cp "../build:../lib/*" blocksworld.DemoConstraint
    
    -- pour la demo de l'exercice 8: 
    	java -cp "../build:../lib/*" blocksworld.DemoPlannificateur
    
    -- pour la demo de l'exercice 9: 
    	java -cp "../build:../lib/*" blocksworld.DemoSolverRegular
    
    -- pour la demo de l'exercice 10: 
    	java -cp "../build:../lib/*" blocksworld.DemoSolverIncrease
    
    -- pour la demo de l'exercice 12: 
    	java -cp "../build:../lib/*" blocksworld.DemoDatabase


