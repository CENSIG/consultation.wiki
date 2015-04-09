# Organisation et choix techniques

## API Rest

### Introduction

Une API rest peut-être considérée comme une interface (façade) offrant
des services à d’autres logiciels.

REST (Roy Fielding) est un style d’architecture bien adapté au protocole
HTTP. Elle permet notamment de séparer l’interface utilisateur de celle
du stockage de données. Cela permet aux deux d’évoluer indépendamment.
Dans un contexte web, l’utilisation d’URI comme représentant d’une
ressource permet d’avoir un système universel d’identification des
éléments de l’application.

Exemple d’URI:

_GET /contributeurs/42_

Dans l’exemple, ci-dessus, on demande d’afficher les informations sur un
contributeur (ressources) dont l’identifiant est 42. Le plus souvent,
les données retournées sont sous une forme structurée à savoir du JSON
ou du XML (Le XML étant de moins en moins utilisé car le Javascript est
fait pour le JSON).

![API Rest](https://cloud.githubusercontent.com/assets/7700239/7062357/aec77544-de9c-11e4-8fa8-c45a70e36cdc.png)

### Technologie

Une API rest peut être conçue avec n’importe quel framework de n’importe
quel langage de programmation. Liste non exhaustive d’outil:

| Langage    | Framework                        |
| :-:        | :-:                              |
| Ruby       | Rails                            |
| PHP        | Laravel, Symphony2, CakePHP, Yii |
| Java       | Spring, Play                     |
| Javascript | NodeJs (Express, Sails)          |
| Python     | Django                           |

**NodeJS**

| Avantages   | Inconvénients                    |
| ---         | ---                              |
| Performance | Complexité du code ?!?!          |
| JSON natif  | Maintenabilité ?!?!              |

**Java et Play**

| Avantages | Inconvénients               |
| --- | --- |                                                                                                        
| Exécution dans le JVM (des années d'expérience et d'optimisation) | Maintenabilité ?!?! |
| Langage compilé |    |
| Code source facile: Même sans grande expérience de Java, il est possible d'avoir un regard sur le code | |
| Application robuste | |
| Hibernate spatial | |

**PHP et Laravel**

| Avantages   | Inconvénients                    |
| ---         | ---                              |
| Code source facile | Performance ?!?!          |
| Maintenabilité plus facile ?!?!  |   |
| Grande liberté dans le structuration de l'application | |

Même si PHP et Laravel peuvent sembler plus facilement maintenables en
raison de la popularité du PHP, Play a de bons arguments à faire valoir.
Même si le Java peut faire peur au premier abord, les framework PHP utilisent eux aussi la POO
(Programmation Orienté Objet) et un petit temps d’adaptation est
nécessaire pour bien comprendre le fonctionnement.

## Le client

Le client représente l’interface qui va interroger l’API. Ce dernier
peut être de différente nature (web, logiciel, application smartphone,
etc...). Pour ce projet, une interface web doit être proposée. Son
principale rôle est de traiter les données reçues depuis l’API. Cette
interface ne se connecte donc pas directement à la base de donnée. Elle
se contente de demander les données à afficher à l’API . L’interface
devra notamment afficher des cartes, des graphiques, etc...

### Single Page App (SPA)

_As rich and responsive as a desktop app but built with HTML5, CSS and_
_Javascript_

Aujourd’hui, les SPA se répandent de plus en plus, et deviennent un
choix «commun» lorsque l’on veut développer un Front riche (souvent
câblé sur des API rest) que l’on souhaite:

* fluide (sans rechargement)
* bien organisé
* maintenable et évolutif

Depuis quelques temps maintenant, les frameworks, type AngularJs,
tiennent le haut du panier et ont largement fait leurs preuves, mais
ils continuent à échouer sur deux sujets pourtant primordiaux dans
beaucoup de cas :

* La performance (rendu initial)
* Le référencement

Aujourd’hui quand on charge une SPA, voici ce qui se passe:

![SPA](https://cloud.githubusercontent.com/assets/7700239/7062788/f1fa1534-dea0-11e4-8cd8-19c7d4dc95e3.png)

Avoir ces quelques secondes à attendre avant de se retrouver dans un
état fonctionnel est peut- être acceptable pour un backoffice. Mais ça
l’est beaucoup moins pour un front riche. Et ce temps aura tendance à
augmenter fortement, parallèlement à l’enrichissement de l’application.

Autre point négatif, le référencement. Les moteurs d’indexation ne
verront pas le contenu du site étant donné que ce dernier sera injecté
via javascript. Cependant, des solutions existent pour fournir
spécifiquement à Google une version correspondante aux snapshots HTML
(Prerender.io). Cette solution fait bien le travail mais cela reste une
gymnastique complexe.

Les SPA posent des problèmes assez gênants. C’est là qu’entre en piste
une nouvelle façon de penser les SPA grâce à ReactJs. Le gros point fort
de React est qu’il est possible d’utiliser ses composants côté serveur:
c’est l’approche **isomorphic**. L’idée de l’isomorphisme est d’être capable
de servir le premier rendu directement par le serveur:

![SPA isomorphic](https://cloud.githubusercontent.com/assets/7700239/7062833/5e611d30-dea1-11e4-853c-e0d83f6136aa.png)

Avec ce système, on répond aux deux problématiques. Les moteurs
d’indexation pourront crawler le site entièrement comme s’il était
composé que de fichiers statiques. La performance du premier rendu sera
augmentée car ne nécessitant pas de Javascript.

### Technologie

**NodeJS**

| Avantages   | Inconvénients                    |
| ---         | ---                              |
| Performance | Complexité car technique récente ?!?! |
| Cohérent avec l'approche isomorphique | |
| JSON natif | |

**PHP et Laravel**

| Avantages   | Inconvénients                    |
| ---         | ---                              |
| Performance | Serveur Apache ?!?! |
| Code source facile | |
| Maintenabilité plus facile ?!?! | |
| Grande liberté dans la structuration de l'application | |

L’approche NodeJS est vraiment intéressante car très approprié dans le
cadre du projet (Rest API). De plus, il s’agit là des techniques qui
constitueront le futur du web (Le futur est aujourd’hui !). Cependant,
la question de la maintenabilité et de la reprise se pose.

L’approche PHP est plus traditionnelle mais peut-être lourde pour une
interface d’affichage.

## Déploiement / Développement continu

Le déploiement d’une application sur un serveur peut s’avérer pénible
pour différente raison:

* Il faut paramétrer les softwares (serveur, etc, ...)

* S’assurer que les versions (des logiciels) coïncident avec celle utilisé
  lors du développement

D’autant plus, si un projet est mené conjointement avec plusieurs
personnes, il est intéressant d’harmoniser l’environnement de
développement. Exemple:

_Un membre de l’équipe met à jour une brique logicielle et développe un_
_code spécifique avec ce dernier. Lorsqu’un autre membre de l’équipe_
_«update» le projet (on considère que le projet est versionné) il se_
_retrouve donc avec un code inutilisable en raison d’une mauvaise version_
_de logiciel._

Comme on peut s’en rendre compte cela peut devenir rapidement ingérable.

C’est là que **Docker** intervient.

Docker permet d’empaqueter une application et ses dépendances dans un
conteneur virtuel. Par exemple, je développe une application avec Ruby
On Rails, j’ai donc besoin d’avoir ruby d’installer. L’idée est de créer un «container» qui disposera de ruby
permettant ainsi d’exécuter l’application.

Le déploiement devient une formalité dans la mesure où on déplace tout
l’environnement de développement. Ceci permet notamment de facilité les
tests de l’application sur des postes différents. L’avantage par rapport
à une machine virtuelle, c’est qu’un container Docker ne nécessite pas
de démarrage. En effet, le container se sert du système hôte pour
fonctionner.

Pour le projet, on peut donc penser à l’architecture suivante:

![Architecture Docker](https://cloud.githubusercontent.com/assets/7700239/7062932/50db7056-dea2-11e4-8da4-c34482324bf4.png)

Afin de favoriser la séparation du client et du serveur (API), deux
containers peuvent être utilisés. Un container pour l’API et un second
pour l’interface cliente.

Pour une installation sans docker, il sera possible de cloner simplement
les dépôts (L’API et l’interface cliente auront chacun un dépôt git
distinct) des deux applicatifs. Cependant, il faudra peut-être installer
les dépendances logicielles pour exécuter les applications.









