* Etat des lieux
* Technologies
* Installation
* Sécurité
* Collections


Un object est lié a un utilisateur->
Des objects sont liés a un projet
Si liaison d'un prototype a projet alors liaison des propriétés au projet
Un prototype peut être modifiée dans un projet, sa base reste inchangée

MIGRATION EKOALIIT -> EKIT.OS

EKOALIT
 
Etat des lieux OIP+AGROOI – Fonctions utilisées
Traductions
Profils
Entites
Menu
Medias

EKIT.OS

TECHNOS/FRAMEWORKS/BASES
https://coreui.io
https://ng-bootstrap.github.io
https://pugjs.org
URL rewrite, nodeJS route will interprete the query and provide the correct DOM content. Use of mongoDb in node JS Apis to provide correct datas.
https://angular.io/
https://nodejs.org
BO routes
FO routes
https://expressjs.com/
https://d3js.org
https://mongodb.com

FONCTIONNALITES
Authentification via token OID
Stockage dans cookies A ENCODER
Vérification du Token au niveau middleware a chaque appel, pas d’exécution si invalide ou expiré
Vérification du droit sur le/les objets désirés au niveau middleware a chaque appel, valeur nulle ou vide si non authorisé (pas d’erreur pour faire comme si cet objet n’existait pas)
//
CONFIGURATION
/opt/srv
/opt/bo
/opt/fo

SYSTEM REPOSITORIES
Core datas collections

DATATYPES (system)
Droits
Super administrateur uniquement
La création d'un datatype impose l'implémentation du composant lié 

USERS
1 utilisateur par défaut (SA) ayant les accès aux bases système, le super Administrateur a et aura toujours accès a la totalité de la base de données.

LANGS (SYSTEM)
Intégration référentiel avec codes ISO
1 langue par défaut a l’initialisation de l’instance exit (language de connection ?)

OBJECTS
owner - creator
L'owner a tous les droits sur l'objet (red,write,delete)

sharers
Utilisateurs avec lesquels l'objet est partagé
`[`
`{_id:xxxxx,`
`rules:{`
`read:bool,`
`write:bool,`
`delete:bool,`
`}},...`
`]` users array with read/write/delete rules per user
projects - [] projects ids whom objects linked to (mutualisation)

OBJECTS_LANGS
objectUID
prop1
prop2

OIP-V2	agrisource.org	151.80.234.26		MongoDB	koala_test			yesi:APoniX7yT2019
OCP	ocp.circasa-project.eu	178.128.203.14		MongoDB	koala			yesi:cROTpon78
ISOLIFE	isolife.ekoal.org	157.230.20.79	DigitalOcean	MongoDB	koala	5cb024648e520755a03397a5	root:2019-AX-iatb	yesi:2019-AX-iatb
								yesi:OIuy2019-AX!
								yesi:OIuy2019-
