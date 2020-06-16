# La pathologie
L’épidémie d’un point de vue pathologique comprend :

-	Un risque de létalité pour l’humain représenté par un modèle mathématique détaillé ci-dessous
-	Des stades d’avancement de la maladie chez la personne
-	Des taux de propagation différents en fonction du contexte dans lequel se trouvent les personnes


## Le risque de létalité :
Le risque de létalité est un pourcentage réprésentant la probabilité pour qu'une personne ait besoin d’assistance médicale afin d'affronter la maladie. Chaque personne a un risque de léthalité qui lui est propre face à la maladie. Ce dernier n'est pas statique pour autant, il évolue et est déterminé à partir d'un modèle qui varie en fonction de l’âge de la personne et du temps à partir duquel il a contracté la maladie.
(L’âge a été choisi comme critère principale pour représenter, dans les grandes lignes, le covid-19)
Ci-dessous vous pourrez donc retrouver sa représentation graphique avec axeX : l’âge de la personne en axeY le risque de létalité que représente la maladie pour lui et à droite un temps t qui représente le nombre de jours depuis la contraction de la maladie.

![modele_rl](https://user-images.githubusercontent.com/22053362/80545629-25d42480-89b4-11ea-8d62-c946b0e6f1ce.png)

En effet comme une maladie évolue progressivement dans le corps en fonction du temps un autre modèle simple à été utilisé simuler ce fait. 
La maladie évolue sur 12 jours, elle croît donc de manière linéaire de t=0 (date de la contraction de la maladie) à t=6 où elle atteindra un pic puis va décroitre de la même manière jusqu’à atteindre de nouveau 0% à t=12.

![model_rt2](https://user-images.githubusercontent.com/22053362/80545620-21a80700-89b4-11ea-90bf-19bce11fd77c.png)


## Les stades d’avancements de la maladie :

L’habitant du village peut atteindre 8 stades différents face à cette maladie :
-	-1 : Hospitalisé. L’habitant a atteint un stade critique et se fait traiter pour essayer d’être sauvé.
-	0 : Immunisé. L’habitant a contracté la maladie et s’en est sorti.
-	1 : Sain. L’habitant n’a encore jamais contracté la maladie.
-	2 : Infecté. L’habitant contracte tout juste la maladie.
-	3 : Symptomatique. L’habitant commence à ressentir les premiers symptômes.
-	4 : Malade. L’habitant tombe malade.
-	5 : Critique. L’habitant est dans un état critique il a besoin de soutien médical
-	6 : Mort. L’habitant a succombé à la maladie
Au départ un habitant (hors ceux contaminés au début du confinement) commence la simulation au stade 1. S’il est contaminé son stade évoluera de cette manière :
-	Stade 1 à t=1
-	Stade 2 à t=2
-	Stade 3 à t=3
-	Stade 4 à t=4
Une fois malade l'habitant peut atteindre un état critique : le Stade 5. Chaque jour qu’il passe au Stade 4 sa résistance à la maladie est mise à l'épreuve par le biais du risque de létalité (RL) qui lui est affilié à ce moment donné. Un chiffre entre 0 et 1 est tiré s’il est inférieur au RL de la personne il passe donc au stade 5. 
Une fois au Stade 5 la personne appelle les urgences et attend d’être pris en charge par le l’hôpital. S’il n’est pas pris immédiatement il devra essayer de vaincre la maladie par lui-même le RL passe alors à : Age/100. A partir de ce moment la personne se bat pour sa survie, un chiffre entre 0 et 1 sera encore une fois tiré. Si ce dernier est inférieur au RL alors la personne succombera cette fois-ci à la maladie.
Néanmoins si la personne contaminée ne succombe pas à la maladie il va alors redescendre graduellement les stades sans passer par le stade 1 mais en allant directement au stade 0 où il sera considéré comme immunisé.

### L’hôpital :
L’hôpital permet de soigner les patients, mais il n’a pas un taux de réussite à 100% ce dernier va reprendre RL pour déterminé si oui ou non il va réussir à sauver la personne. La personne sera traitée un jour, si l’efficacité du traitement (chiffre tiré entre 0 et 1) est inférieure au RL alors elle ira au cimetière et libèrera une place à l’hôpital, sinon elle restera 2 jours supplémentaires pour finaliser le traitement et devenir immunisée.

## La contamination :
La contamination ne se fait qu’à partir du Stade 3 et entre les nœuds interconnectés.
La contamination a un taux fixe en fonction du lieu où interagissent les personnes. Si les personnes sont chez elles alors le pourcentage de chance de se faire contaminer est de 60%. Si elles sont dans le supermarché le taux est de 30% de chance de se faire contaminer.

### Le supermarché :
Au début de la simulation chaque personne reçoit une quantité de nourriture qui va être partagé avec son entourage. 3 fois par jours les personnes dans l’entourage vont manger et puiser dans les ressources. Lorsque les ressources sont vides une personne va donc quitter son entourage et aller au supermarché. Il va alors s’interconnecté à tous les nœuds présents dans le supermarché. 
Note : Pour aller au super marché il faut être d'un stade entre 0 et 4. Les Stades 5 restent chez.
