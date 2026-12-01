# Notes de version des ressources GN

Les versions publiées sont listées dans `versions.json` (lu par GN_Bridge). Ce fichier détaille ce qui change d'une version à l'autre.

---

## Renommage OPW vers GN (03/11/2026)

Toutes les ressources OPW s'appellent désormais GN_*. **Aucun alias : les anciens noms ne fonctionnent plus.**

- Global `GN`, permissions `gn.<ressource>.admin`, hub `/gn`, tables `gn_*`, comptes `GN-####-####`.
- `GN_Fuel` désigne l'ex-opw_fuel. L'ancien script GN_Fuel n'est plus pris en charge, ni ses niveaux en litres.
- `opw_notif`, `opw_location` et `opw_minimap` ne sont plus détectés.

## GN_Society et mises à jour du 01/12/2026 (bis)

**Nouvelle ressource**

- **GN_Society 1.3.1** : socle RH commun des ressources GN. Sociétés des jobs, jobs et grades créés en jeu, droits par grade, bureau du patron (équipe, avertissements, notes internes, candidatures), service et pointeuse, salaires payés par la société, coffres par grade, application lb-phone « Entreprise », API publique. Elle remplace esx_society et esx_service, et répond à leur place aux scripts qui les appellent. La 1.3.1 corrige une erreur à la déconnexion d'un joueur en service.

**Ressources reliées à GN_Society**

- **GN_Police 1.21.0, GN_Ambulance 1.6.0, GN_Restaurant 1.25.0, GN_Taxi 1.3.0, GN_Vigneron 1.2.0** : prise et fin de service déclarées à GN_Society (heures comptées, salaires payés en service) ; embauche, grade, renvoi et prime du tableau du patron passent par elle.
- **GN_Dealership 1.8.0** : service des vendeurs déclaré à GN_Society.
- **GN_Customs 1.33.0, GN_MDT 1.4.0, GN_News 1.3.0** : embauche, grade, renvoi et prime passent par GN_Society ; GN_MDT affiche aussi les heures de la pointeuse.
- **GN_Bridge 1.12.0** : `GN.Framework.SetDuty` (état en service sans changer de job) et `GN.Framework.SetPaycheck` (couper la paie automatique du framework) ; quand esx_society est arrêté, les sociétés sont déclarées à GN_Society.

**Autre**

- **GN_Clothing 1.19.0** : lieux placés et déplacés en caméra libre depuis le panel, métier des vestiaires choisi dans la liste des jobs.

## Nouvelles ressources et mises à jour du 01/12/2026

**Nouvelles ressources**

- **GN_Notify 1.0.0** : notifications en toasts à thèmes, contenu riche (codes couleur GTA, icônes, images), sons GTA, réglages par joueur, interception des notifications des autres scripts (ox_lib, ESX), panel `/notifadmin`, API.
- **GN_Weather 1.1.0** : météo et heure par région (ville, côte, désert, Mont Chiliad, Cayo Perico), saisons calées sur le vrai calendrier, cycle jour et nuit réglable, neige au sol, sol mouillé, brouillard, vent et vagues, événements extrêmes, température ressentie, API, version lite.
- **GN_Radio 1.1.0** : talkie-walkie sur pma-voice, fréquences libres et réservées par métier, portée et grésillement, scanner, brouilleur, bouton d'urgence vers le dispatch, radio FM, API, version lite.
- **GN_Needs 1.0.0** : faim, soif, stress, fatigue, hygiène et vessie gérés par le serveur, compatibles esx_status et esx_basicneeds, effets à l'écran, distributeurs, douches publiques et toilettes, API.
- **GN_AutoEcole 1.0.0** : code de la route, examens de conduite, bateau et pilotage, leçons avec un moniteur joueur, stage de récupération de points, application lb-phone, panel `/autoecoleadmin`, API.

**Mises à jour**

- **GN_Bridge 1.9.1** : GN_Notify détecté en premier pour les notifications (1.8.0), GN_Needs en premier pour la faim et la soif de `GN.Status` (1.9.0) ; GN_Needs, GN_Radio, GN_Weather et GN_AutoEcole reconnues parmi les ressources GN.
- **GN_Ambulance 1.5.0** : avec GN_Weather, température du patient dans la fiche, hypothermie et coup de chaleur, gestes Réchauffer et Rafraîchir.
- **GN_Clothing 1.18.0** : chaleur de chaque vêtement, réglable par modèle et lue par GN_Weather (export `GetWarmth`, migration 11) ; météo de GN_Weather mise en pause pendant la scène de connexion (1.17.1).
- **GN_Customs 1.32.0** : pneus été, hiver ou toutes saisons et adhérence selon la route avec GN_Weather, batterie et carrosserie au carnet d'entretien, usure selon la météo (1.31.0) ; option « Radio de bord » pour GN_Radio (1.32.0).
- **GN_Housing 1.11.0** : météo de GN_Weather mise en pause dans les intérieurs IPL (1.10.1) ; lit et douche reliés à GN_Needs (fatigue, hygiène).
- **GN_Identity 1.4.0** : API 1.2.0, preuve d'examen donnée par GN_AutoEcole pour obtenir le permis.
- **GN_MDT 1.3.0** : fréquence radio des patrouilles et bouton d'urgence de GN_Radio au dispatch.
- **GN_News 1.2.0** : export `PublishSystemArticle`, pour qu'une ressource publie un article seule (bulletin météo de GN_Weather).
- **GN_Vigneron 1.1.1** : climat à la parcelle avec GN_Weather (gel, grêle, note du millésime).

## GN_Vigneron 1.0.3 (24/11/2026)

- Correctif : on passait à travers les fûts posés sur le chantier de la cave ; ils sont maintenant posés à leur place avec leur collision.

## GN_Vigneron 1.0.2 (24/11/2026)

- **Modèles 3D refaits** sous Blender : fûts et mobilier de cave, machines, vignes et petits objets, avec des matériaux communs et des textures intégrées aux modèles (le fichier `gnvigne_tools.ytd` n'existe plus).
- **Icônes d'items refaites** dans `install/images` : à recopier dans `ox_inventory/web/images`.

## Liste blanche de l'API en cases à cocher (22/11/2026)

Dans le panel de chaque ressource, la liste blanche de l'API (les ressources autorisées à appeler ses exports) se règle maintenant en cochant les ressources du serveur, au lieu de taper leurs noms. Les ressources GN sont en haut de la liste, un interrupteur autorise tout (`*`), et chaque changement est enregistré tout de suite.

Ressources concernées : GN_Ambulance 1.4.0, GN_Bank 1.8.0, GN_Casino 1.1.0, GN_Clothing 1.17.0, GN_Customs 1.30.0, GN_Dealership 1.7.0, GN_Doorlock 1.26.0, GN_Fuel 1.10.0, GN_Garage 1.5.0, GN_Housing 1.10.0, GN_Identity 1.3.0, GN_Invoice 1.3.0, GN_MDT 1.2.0, GN_News 1.1.0, GN_Police 1.20.0, GN_Prison 1.1.0, GN_Restaurant 1.24.0, GN_Taxi 1.2.0, GN_VehicleKeys 1.8.0.

## GN_Vigneron 1.0.1 (22/11/2026)

La ressource est **terminée** : les étapes 16c à 18 du cahier ajoutent les derniers gestes et les grandes cuves, l'**application lb-phone** et l'**API publique 1.0.0** (exports, événements et hooks, documentés dans `EXPORTS.md`). La 1.0.1 ajoute la liste blanche de l'API en cases à cocher.

## GN_Vigneron 0.19.0, en développement (20/11/2026)

Nouvelle ressource, **pas encore finie** : il manque l'application lb-phone, l'API publique et la documentation (étapes 17 et 18 du cahier). La version 1.0.0 viendra avec elles.

- Domaines viticoles placés depuis le panel (job et société créés), parcelles avec rangs de vignes, six cépages, pousse en temps réel et météo.
- Entretien des vignes (taille, arrosage, désherbage, traitement) et vendange à la main ou au tracteur.
- Cave en 3D à la souris : foulage, pressurage, fermentation en cuve, élevage en fûts, assemblage, mise en bouteille et étiquetage ; vin effervescent et distillation à l'alambic.
- Caveau avec dégustation et clients PNJ, vente aux négociants, marché, commandes des restaurants GN_Restaurant (1.23.0) facturées par GN_Invoice, concours, enchères et bouteilles de collection, casier à vin GN_Housing (1.9.0).
- Ouvriers PNJ, tableau du patron (équipe, améliorations), véhicules par GN_Garage.
- Props faits sous Blender (dossier `stream`), animations propres à la ressource.

## GN_Housing 1.9.0 et GN_Restaurant 1.23.0 (17/11/2026)

- **GN_Housing 1.9.0** : pour chaque meuble à coffre, Panel › Mobilier permet de limiter les objets acceptés (par début de nom d'item) et de lui donner une étiquette que d'autres ressources peuvent lire ; un objet refusé ne peut pas y entrer. Nouveaux exports `AddCatalogItem` (une ressource ajoute son propre meuble au catalogue) et `GetStashTag`. API 2.2.0.
- **GN_Restaurant 1.23.0** : nouvel export `AddToStorage(id, objets)` pour déposer des objets dans la réserve d'un restaurant (liste blanche). Onglet « Vins » du bureau du patron, actif seulement avec la ressource GN_Vigneron (à venir) : commandes de vins aux domaines, livrées au quai et facturées par GN_Invoice.

## GN_Bridge 1.7.2 (16/11/2026)

- GN_Vigneron et GN_Vigneron_Lite reconnues parmi les ressources GN (hub `/gn`, liste blanche des API), en vue de la prochaine ressource GN_Vigneron.

## GN_Casino 1.0.2 (15/11/2026)

- **Machines à sous dans l'ordre de GTA** : le levier de la machine s'abaisse avec le joueur, les rouleaux partent quand il est en bas, et le gain est versé à leur arrêt. On se lève avec Retour arrière ou Échap, avec l'animation de sortie.
- **Roue de la fortune** : courte animation d'élan, puis la roue ralentit jusqu'au segment gagné ; le lot est remis à son arrêt (le tour est compté dès le lancer).
- **Nouvelle planche de symboles de la roue** (`stream/vw_prop_vw_luckywheel.ytd`) : jeton, ticket et BONUS à la place des symboles d'origine ; les autres textures sont celles du jeu.
- **`/casinodebug`** (permission test) : chaque étape des machines à sous et de la roue dans la console F8, et un panneau d'état assis à une machine.

## GN_Casino 1.0.1 (14/11/2026)

- **Machines à sous et roue de la fortune** : le joueur est animé par des scènes synchronisées en réseau, comme dans les scripts Rockstar ; les autres joueurs voient l'animation. La roue joue les bons clips GTA (homme et femme) et s'arrête sur le segment gagné.
- **Tables reprises de GTA** : cartes de chaque place et du croupier au blackjack, cartes et jetons Ante / Pair Plus / Play au poker, jetons sur la bonne case à la roulette, places dans l'ordre du jeu, croupier bien placé.
- **Caméras des tables** : vue assise puis vue de la table au blackjack et au poker ; vue du tapis puis de la roue à la roulette. La touche caméra passe de l'une à l'autre.
- 4e table de poker dans la salle VIP du Diamond (migration 8, appliquée au démarrage).
- Correctif : erreur `client/api.lua:49` au démarrage.

## GN_Prison et GN_Casino, mises à jour du 14/11/2026

**Nouvelles ressources**

- **GN_Prison 1.0.0** : prison complète. Bolingbroke est prêt à l'emploi, et d'autres prisons se créent en jeu. Peines purgées en ligne, écrou, vie en détention, travaux, trafic, évasions, sortie et caution, métier de gardien, application lb-phone, API publique, version lite. Si GN_MDT 1.1.7 est démarré, la tablette passe par elle pour les peines.
- **GN_Casino 1.0.0** : casino complet dans le Diamond. Jetons en item (`casino_chip`, 1 jeton = 1 $), caisse, machines à sous, roue de la fortune, blackjack, poker trois cartes, roulette, Inside Track (courses de chevaux), carte membre (`casino_card`), VIP, fidélité, métier casino, API publique, version lite. Tables SQL dans `install.sql`.

**Mises à jour**

- **GN_MDT 1.1.7** : quand GN_Prison est démarrée (réglage « GN_MDT » coché), la prison de la tablette passe par elle (libération, modification des peines, liste des détenus, même hors ligne). Une peine de la prison interne encore en cours est transférée.
- **GN_Police 1.19.0 et 1.19.1** : export `AddEvidence` (empreinte ou trace de sang laissée par une autre ressource) ; avec GN_Prison, les menottes et l'escorte restent en place jusqu'à l'arrivée ou l'écrou, et les menottes prises reviennent à l'agent.
- **GN_Doorlock 1.25.0** : export `StartMinigame` pour ouvrir un mini-jeu d'effraction (circuit, mot de passe, molette, suite de chiffres) chez un joueur, sans porte.
- **GN_Bank 1.7.0** : exports `ListAtms` et `SetAtmDisabled` : un distributeur peut être mis hors service pendant un temps, puis revient tout seul.
- **GN_Bridge 1.7.1** : GN_Prison et GN_Casino (et leurs versions lite) reconnues parmi les ressources GN (hub `/gn`, liste blanche des API).

## GN_Police 1.18.0 et GN_MDT 1.1.6 (14/11/2026)

- **Caméra-serpent** (GN_Police) : item `police_snakecam` (armurerie) et droit « Caméra-serpent ». Face à une porte, l'agent se met à genoux et glisse la caméra dessous pour voir de l'autre côté (déplacement au clavier, réglages `snakecam.length` et `snakecam.speed`). Clic gauche pour prendre une photo ; les agents proches peuvent regarder la même vue.
- **Reconstitution de scène** (GN_Police) : depuis le labo, sur un sachet ou une analyse, les preuves laissées autour de la même scène réapparaissent sur place (douilles, impacts avec la trajectoire du tir, sang, empreintes, étiquettes 3D). Réglages `recon.radius` et `recon.minutes`. `/policetest recon` joue une scène fictive.
- **Depuis un rapport** (GN_MDT 1.1.6) : bouton « Reconstituer la scène » dans la carte Preuves des rapports créés par le labo de GN_Police.
- **API GN_Police 1.1.0** : événements du grappin, de la caméra-serpent et de la reconstitution, hook `beforeGrapple`, lectures `GetReportScene` et `ReconstructReport`. Icônes `police_grappler` et `police_snakecam` dans `install/ox_inventory/web/images`.
- Caméra-serpent et reconstitution sont absentes de la version lite.

## GN_Police 1.13.0 (12/11/2026)

- **Herses à longueur réglable** : pendant la pose, la molette ajoute ou retire des éléments (1 à `road.spikesMax`, 6 par défaut). Une herse longue ne consomme qu'un objet et compte pour une seule pose.
- **Grappin de capture** : item `police_grappler` (armurerie, certification « Conduite d'interception », nouveau droit « Grappin de capture »). Installé à l'avant d'un véhicule d'urgence, il se tire au volant (touche J par défaut, ou F6) sur le véhicule juste devant. La voiture accrochée ralentit jusqu'à l'arrêt ; le câble casse si l'écart devient trop grand, et le grappin peut être retiré à pied après un délai. Absent de la version lite.
- Animations propres pour installer, démonter et retirer le grappin. Un voleur PNJ abandonne la voiture harponnée et s'enfuit à pied.
- Le modèle 3D du grappin vient de la ressource séparée `GN_Police_props` (à démarrer avant GN_Police) ; sans elle, le treuil de GTA est utilisé.

## GN_Ambulance 1.3.4 et GN_Police 1.10.1 (11/11/2026)

- **GN_Ambulance 1.3.4** : la perte de sang remettait parfois la vie à 100 % au lieu de l'enlever (dégâts reçus en nombre à virgule, mal lus par GTA) ; ils sont maintenant arrondis en entier. Un joueur à terre ou K.O. garde une vie au minimum au lieu de remonter à 100 %, et le HUD n'affiche plus une vie pleine ; au relevé, la vie est celle du soin.
- **GN_Police 1.10.1** : même correctif pour la morsure du chien (K9), dont les dégâts sont arrondis en entier.

## GN_Restaurant 1.22.3 (11/11/2026)

- **Écrans sur les props** : la borne, l'écran des commandes en cuisine et le menu sont des écrans posés dans le restaurant, qu'on utilise au curseur ; plus d'interface plein écran. Le menu remplace l'écran GTA et `Config.MenuBoard`.
- **Caisse** : nouveau point « Caisses » au panel (5 au plus). Un employé en service encaisse un client joueur, qui accepte ou refuse sur son écran ; payé, le ticket part en cuisine à son nom.
- **Marque** : le logo (URL) et la couleur de chaque restaurant sont peints sur les sacs, gobelets, boîtes à pizza, papiers de plateau et sur les écrans.
- **Clients PNJ** : jauge de patience et expression du visage visibles par les joueurs proches, note du repas de 1 à 5, repas pris à table ; note moyenne et avis dans les stats du patron.
- **Livraisons à la porte** : le livreur frappe et remet la commande. **Adresses de livraison** par restaurant, placées au panel en caméra libre et à la suite (porte et sortie du client).
- **Finitions** : réglages `kitchen.cook3d`, `kitchen.cookSpeed`, `meal.*` et `brand.*` ; nouvelles fonctions et nouveaux événements dans l'API (`EXPORTS.md`). La version lite garde la cuisine 3D, la borne, l'écran des commandes, le menu, les PNJ et les livraisons ; elle n'a ni caisse, ni marque, ni plateau posé.

## GN_Restaurant 1.14.0 (11/11/2026)

- **Cuisine 3D à la souris** à la place des mini-jeux : le cuisinier se place devant l'appareil (cible « Cuisiner »), caméra du poste et curseur, ingrédients pris dans son inventaire. Postes : **plaque** (steaks à retourner, cheese qui fond), **friteuse** (paniers à descendre dans l'huile, cru, cuit puis brûlé), **plan de préparation** (burger monté couche par couche entre le pain du bas et celui du haut, sauces), **four** (pizzas et desserts), **fontaine à soda** (gobelet, glaçons, sirop, couvercle). Café, bar, tireuse et food trucks gardent une préparation simple avec une barre de progression.
- **Plats composés** : un item par plat (`burger`, `pizza`, `soda`, desserts…), la composition est gardée en métadonnée. Nouveaux ingrédients, avec leurs images dans `install/ox_inventory/web/images`. Les anciens plats restent utilisables mais ne sont plus fabriqués.
- **Repas sur plateau** : un plateau garni se pose sur une table et se mange une bouchée à la fois ; on peut le reprendre ou le débarrasser. Les plateaux posés restent après un redémarrage (table `gn_restaurant_meals`).
- **Nouvelle dépendance** : la ressource de modèles `GN_Restaurant_props` (props `gnresto_`), à démarrer avant GN_Restaurant.

## Animations de GN_Police, GN_VehicleKeys, GN_Restaurant et GN_Bank (11/11/2026)

Animations fournies avec chaque ressource (dossier `stream`), réglées dans `config.anims.lua` (chacune désactivable), avec repli sur les animations GTA si un fichier ne se charge pas. Les objets tenus en main se placent avec `/gnprop` de GN_Bridge 1.7.0.

- **GN_Police 1.10.0** : menottes, reddition, fouille, escorte et portage, ramasser ; les gestes à deux (agent et personne) sont synchronisés.
- **GN_VehicleKeys 1.7.0** : télécommande, clé donnée et reprise, crochetage, câblage, serrurier, PNJ apeuré qui donne ses clés.
- **GN_Restaurant 1.6.0** : four, grill, friteuse, planche, café, tireuse et bar, caisse, sacs remis et repris, manger, boire, siroter, grignoter.
- **GN_Bank 1.6.0** : distributeur (carte, dépôt, retrait, attente, sortie) et argent donné ou reçu.

## Mise à jour du 11/11/2026

- **GN_Fuel 1.9.0** (depuis 1.3.0) : animations fournies avec la ressource (dossier `stream`) : pistolet décroché, tenu en main droite et raccroché, trappe et bouchon, remplissage, jerrican, borne électrique, paiement à l'écran de la pompe ou par carte. Réglées dans `config/anims.lua`, repli sur les animations GTA. Modèle de pompe choisi dans l'éditeur de station. La borne `prop_electric_01` et sa prise viennent de [lc_fuel](https://github.com/LeonardoSoares98/lc_fuel) (licence GPL-3.0, texte dans `licenses/`).
- **GN_Bridge 1.7.0** : outil `/gnprop` pour placer à la souris les objets tenus en main par les ressources GN (pose figée, caméra, gizmo), avec la ligne de configuration à copier.
- **GN_Customs 1.29.2**, **GN_Housing 1.8.1**, **GN_Doorlock 1.24.4**, **GN_Identity 1.2.1** : objets tenus en main déclarés pour `/gnprop` ; positions des objets du mécanicien réglées dans GN_Customs.
- **GN_Identity 1.2.2** : un achat de véhicule ne donne plus qu'une seule carte grise automatique (il en arrivait parfois deux).
- **GN_Dealership 1.6.1** : l'application lb-phone de la concession se déclare même quand lb-phone démarre après elle (nouvel essai pendant une minute).

## GN_Doorlock 1.24.3 (10/11/2026)

- **Ouverture pilotée** des garages, portails et barrières : la porte monte et descend à vitesse constante, sans l'ouverture automatique du jeu. **Anti-écrasement** : un joueur, un PNJ ou un véhicule sous la porte la fait remonter. Durée d'ouverture réglable par porte (`Config.Pilot` par défaut).
- **Mini-jeux d'effraction façon GTA Online** : piratage « circuit » et « mot de passe » (choix par porte ou au hasard), **molette** pour les coffres-forts.
- **Interaction par porte** : touche E et target, touche E seulement, ou target seulement.
- **Debug et diagnostic** : `/doorlockdebug` et panel (fiche de la porte visée, zones, ouverture pilotée, résumé à l'écran, journal F8 et console serveur), diagnostic des portes et de la configuration.
- **Correctif** : une porte verrouillée pouvait s'ouvrir après le chargement du personnage ; les portes perdues par le jeu sont maintenant réparées automatiquement.

## GN_Doorlock 1.16.5 (10/11/2026)

- **Cadenas 3D placé à la main** : fiche d'une porte › Cadenas 3D, à viser en caméra libre (poignée, serrure, digicode…), 6 m au plus du centre de la porte. Aussi dans la lite.
- **Fiche d'une porte en onglets** (Général, Accès, Comportement, Options, Outils) avec un seul bouton Enregistrer.
- **Assistant de création** en 6 étapes (bouton « Nouvelle porte », ou `/doorlock` en visant une porte) ; le type est proposé d'après les battants choisis.
- **Digicode 3D** : le digicode posé devient un vrai clavier sur le mur, sur lequel on tape le code à la souris (caméra rapprochée, animation). Réglages dans `Config.Keypad3D`. Absent de la lite ; une porte à code sans digicode posé garde le clavier à l'écran. Les digicodes déjà posés sont à replacer.
- **Portes refermées en douceur** avant d'être verrouillées (garages, portails, barrières), et une porte verrouillée que le jeu rouvre est refermée.
- Listes avec recherche dans les accès et les outils, code PIN saisi dans la carte du digicode, export / import JSON avec la position du cadenas.

## GN_Doorlock 1.12.0, GN_Bridge 1.6.0, GN_Housing 1.8.0, GN_Police 1.3.0, GN_Clothing 1.16.0 (10/11/2026)

**Nouvelle ressource**

- **GN_Doorlock 1.12.0** : portes verrouillées créées en jeu (simples, doubles, portails, garages, barrières, cellules, coffres-forts, portes posées par prop), groupes, accès par job et grades, gang ou joueurs, clés en items et serruriers, badges GN_Identity, codes PIN, horaires, accès temporaires, ouverture depuis un véhicule, télécommandes, sonnettes. Effraction (crochetage, thermite, piratage, bélier) avec mini-jeux et réparation. Cadenas 3D, animations propres, import depuis ox_doorlock, qb-doorlock et nui_doorlock, export JSON, panel d'administration, API publique 1.0.0 (`EXPORTS.md`), version lite gratuite `GN_Doorlock_Lite`. Items et images dans `install/`.

**Mises à jour**

- **GN_Bridge 1.6.0** : module `GN.Doorlock` (détection de GN_Doorlock, ox_doorlock, qb-doorlock). Avec GN_Doorlock, une ressource GN peut créer et tenir à jour ses propres portes. GN_Doorlock_Lite, sans API, n'est pas détectée.
- **GN_Housing 1.8.0** : avec GN_Doorlock, les portes déclarées dans l'éditeur d'un bien MLO deviennent des portes GN_Doorlock (propriétaire, locataire et porteurs de clé ; crochetage si le cambriolage est actif, bélier si la perquisition l'est). Le verrou du bien et les portes restent synchronisés. Sans GN_Doorlock, rien ne change.
- **GN_Police 1.3.0** : avec GN_Doorlock, la porte de type « cellule » la plus proche du point de cellule (4 m) se verrouille quand la personne y est placée et se déverrouille à sa sortie.
- **GN_Clothing 1.14.0 à 1.16.0** : clone du personnage au centre de l'inventaire, avec la tenue autour et l'aperçu au survol ; il joue aussi les animations d'habillage. Case de la tenue allumée pendant le glisser d'un vêtement (rouge si l'autre sexe). Paramètres du joueur dans l'inventaire (affichage du personnage, rotation, hauteur et distance du clone). Nécessite le fork ox_inventory du dépôt.

GN_Housing 1.8.0 et GN_Police 1.3.0 utilisent `GN.Doorlock` : mettez GN_Bridge à jour en 1.6.0 en même temps.

## GN_Ambulance 1.3.1 (09/11/2026)

- **Régénération naturelle de GTA bloquée** : sous 50 PV, la vie ne remonte plus toute seule ; seuls les soins, bandages, trousses et repas en rendent. Réglage `Config.NaturalRegen` (`false` par défaut, `true` pour remettre la régénération du jeu).

## GN_Customs 1.29.1 (09/11/2026)

- **Ponts élévateurs** à deux colonnes dans les ateliers : /customadmin › atelier › Mécanicien › Ponts élévateurs (6 par atelier, placement avec un fantôme). Modèles **en add-on** dans `stream/` (`gncustom_tr_prop_tr_car_lift_01a`, `gncustom_m25_2_int_02_post_lift`, déclarés par `gncustom_carlift.ytyp`), indépendants des DLC du build du serveur.
- **Commande** : action « Pont élévateur » des menus métier (target ou F6) ; le mécanicien va au bouton de la colonne, ↑ pour monter, ↓ pour descendre. Tous les joueurs voient le chariot bouger.
- **Véhicule** : pris quand le pont quitte le sol, rendu quand il redescend. En l'air, personne n'y monte, et GN_Garage refuse de le ranger ou de le mettre en fourrière.
- **Entretien F6** : hauteur réglée automatiquement selon la pièce, avec les animations « roue debout » et « sous le véhicule debout ».
- **Réglages** : /customadmin › Paramètres › Pont élévateur (vitesse, hauteur max) et `config/carlift.lua`.
- **API 2.5.0** : `ListLifts`, `GetLift`, `SetLiftHeight`, `IsVehicleOnLift`, événements `liftMoved`, `vehicleLifted`, `vehicleLowered`, hook `beforeLiftMove`.
- Auteur des ressources GN affiché « GN By MGFX » dans les fxmanifest.

## GN_Customs 1.21.1 (08/11/2026)

- **Animations custom** fournies avec la ressource (dossier `stream`), une par geste du mécanicien : réparer, travailler sous le capot, changer une roue, nettoyer, diagnostic, crocheter, travailler sous le véhicule, retourner un véhicule, fourrière (bloc-notes).
- Réglées dans `config/anims.lua` (`Config.CustomAnims`), chacune désactivable ; si un fichier ne se charge pas, l'animation GTA d'avant est jouée à la place.

## GN_Bridge 1.5.1 et GN_Clothing 1.13.1 (08/11/2026)

- **GN_Bridge 1.5.1** : chaque vérification des mises à jour écrit une ligne en console : la liste des ressources en retard avec leur changelog, « les N ressources GN installées sont à jour », ou la raison d'un échec (HTTP, fichier illisible, vérification désactivée). `gn updates` dans la console du serveur vérifie tout de suite.
- **GN_Clothing 1.8.0 à 1.13.1** : animations fournies avec la ressource (dossier `stream`) pour enfiler et retirer chaque pièce : tête (chapeau, masque, lunettes, boucles d'oreilles), buste (haut, sous-vêtement, gilet, collier, sac, tenue complète), mains (gants, montre, bracelet), pantalon et chaussures en corps entier. Réglées par pièce dans `Config.CustomAnims`, repli sur les animations GTA. Commande `/clothinganim <pièce> <on|off>` pour les voir. Les poses de l'écran des personnages ajoutées en 1.13.0 ont été retirées en 1.13.1.

## GN_Housing 1.7.0 et GN_Identity 1.2.0 (08/11/2026)

- **GN_Housing 1.7.0** : huit animations fournies avec la ressource (dossier `stream`) : clé dans la serrure, sonner et frapper à la porte, fouille du coffre, remise des clés, signature du contrat, présentation par l'agent, cambriolage, perquisition.
- **GN_Identity 1.2.0** : animations fournies avec la ressource : regarder sa carte, la montrer (et celui qui la regarde), scanner de la police, guichet (l'agent tape et tend la carte, le joueur la prend). Correctif : « Ajouter une catégorie » au guichet ne transmettait pas la catégorie.
- Dans les deux ressources, chaque animation se coupe dans `Config.CustomAnims` ; si un fichier ne se charge pas, l'animation GTA d'origine est jouée à la place.

## GN_Ambulance 1.3.0 (08/11/2026)

- **Animations custom** fournies avec la ressource (dossier `stream`) : patient allongé sur le brancard (conscient ou inconscient), poussée du brancard, attente des soins selon la zone blessée, gestes du secouriste (compression, pansement, attelle, suture, garrot).
- Chaque animation se coupe dans `Config.CustomAnims` ; si un fichier ne se charge pas, l'animation GTA d'origine est jouée à la place.

## GN_Ambulance 1.2.0 (08/11/2026)

- **Missions PNJ refaites** : missions perso lancées depuis le menu F6, objets requis pour chaque geste (défibrillateur, sédatif, crème contre les brûlures, etc.), PNJ médecin et bonus de fin de mission, brancard repris.
- **Base de données** : migration 4 (table `gn_ambulance_mission_spots`), appliquée au démarrage.
- **ox_inventory** : nouveaux items dans `ox_items.lua`, images dans `install/ox_inventory/web/images` à copier dans `ox_inventory/web/images`.

## GN_Identity 1.1.0 et GN_Ambulance 1.1.1 (07/11/2026)

- **GN_Identity 1.1.0** : conditions d'achat par document et par catégorie de permis, réglées dans le panel (licence esx_license / QBCore, ou autre papier GN : le permis C exige le B). Permis de conduire, bateau, pilote et port d'arme achetés au guichet, qui indique ce qui manque. Plaque et image du véhicule sur la carte grise (image lue dans GN_Garage).
- **GN_Ambulance 1.1.1** : `/revive me`, `/heal me` et `/kill me` visent soi-même ; `/heal`, le lit de l'accueil et l'export `Heal` remettent aussi la faim et la soif au maximum ; commande `/blessures` retirée.

## Mise à jour du 07/11/2026

**Nouvelles ressources**

- **GN_Police 1.2.0** : métier de policier sur le terrain (départements et commissariats, service, menottes, fouille, contrôles, garde à vue, armurerie, route, preuves, K9, hélicoptère, missions PNJ animées, tableau du patron, API, version lite). Remplace esx_policejob.
- **GN_Ambulance 1.1.0** : mort des joueurs et métier d'ambulancier (services médicaux et hôpitaux, réanimation, blessures, soins en mini-jeux, brancard, pharmacie, morgue, application lb-phone, tableau du patron, API, version lite). Remplace esx_ambulancejob : arrêtez-le, ou coupez « GN_Ambulance gère la mort des joueurs ».
- **GN_Clothing 1.7.7** : vêtements en items ox_inventory et slots d'équipement, sélection des personnages, identité et créateur, magasins avec stock et soldes, coiffeur et tatoueur façon GTA Online, vestiaires de métier, panel et statistiques, API, version lite. Remplace esx_skin et skinchanger. Images dans la ressource GN_Clothing_images.
- **GN_Identity 1.0.0** : papiers officiels (carte d'identité, passeport, permis et licences synchronisés avec esx_license, cartes grises, cartes professionnelles), points de permis, guichet de mairie, faux papiers, contrôle par la police, application Wallet, API, version lite.
- **GN_Restaurant 1.1.0** : restauration générique (fast-food, restaurant, bar, café, food truck), cuisine en mini-jeux, borne libre-service, salle et réservations, clients PNJ, approvisionnement, livraisons, alcool, application lb-phone GN Food, API, version lite.
- **GN_News 1.0.0** : métier de journaliste (médias concurrents, articles et relecture, journal papier, application lb-phone GN News, carte de presse, reportage et drone, directs, alertes à couvrir, publicités, API, version lite).

**Mises à jour**

- **GN_Bridge 1.5.0** : module GN.Status faim et soif (esx_status, QBCore), module emotes, adaptateurs de vêtements, GN_MDT détecté en premier comme dispatch, lb-phone étendu (Wallet, mail, localisation, déverrouillage), `GN.Invoice.Pay`. Requis par GN_Police, GN_Clothing, GN_Ambulance et GN_Restaurant.
- **GN_MDT 1.1.5** : tablette façon iPad (accueil, apps, dock, sélecteur d'apps), panneau d'appel en jeu, patrouilles, alertes automatiques, amendes et convocations par mail, mandats de localisation et de déverrouillage du téléphone, formations des agents pour GN_Police, dossiers médicaux ouverts à GN_Ambulance.
- **GN_Dealership 1.6.0** : concessions métier (achat payé par la société du job, grade minimum par concession et par véhicule, livraison au garage métier GN_Garage, remise en %). Migration SQL 005. Police, Ambulance et Restaurant achètent désormais leurs véhicules ici, et les sortent par GN_Garage.
- **GN_Customs 1.12.1** : portes, capot et coffre ouverts selon la pièce travaillée (réglage par atelier), tunnels de lavage façon GTA, couleurs de peinture addon lues depuis la ressource `gn_paints`.
- **GN_Bank 1.3.0** : application Wallet de lb-phone (opérations du compte courant, message à chaque virement).
- **GN_Garage 1.4.1** : GN_Ambulance dans la liste blanche par défaut de l'API. Si la liste a déjà été enregistrée dans le panel, l'y ajouter à la main.

---

## Versions publiées le 03/11/2026

- **GN_Bridge 1.1.3** : Socle GN.Api pour les exports publics, relais de toutes les alertes GN.Dispatch, journal aligne malgre les champs vides, hierarchie des groupes dans les permissions.
- **GN_Bank 1.2.0** : API d'exports 2.0.0 (anciens exports retires), facade de distributeur realiste, application lb-phone refaite, choix de la carte au paiement.
- **GN_Customs 1.9.0** : Preparation (kit drift, transmission, boite), taille et largeur des roues, carnet d'entretien et usure des organes, application lb-phone, API d'exports 2.0.0 (anciens exports retires).
- **GN_Dealership 1.5.0** : Reprise selon le carnet d'entretien, types de garage et kilometrage lus depuis GN_Garage, application Concession refaite, API d'exports 2.0.0 (anciens exports retires).
- **GN_Fuel 1.3.0** : Facteur de consommation par vehicule, commande /fuelconso, API d'exports 2.1.0 (anciens exports retires). Prend le nom de l'ancien script GN_Fuel, qui n'est plus pris en charge.
- **GN_Garage 1.4.0** : Kilometrage des vehicules, types de garage forces par modele, nombre de places, masquage du HUD a l'ouverture, API d'exports 2.0.0 (anciens exports retires).
- **GN_Housing 1.6.1** : Catalogue de 106 interieurs, vie quotidienne, multi-agences, application Dynasty, menu F6 de l'agence, zones MLO, API d'exports 2.0.0 (anciens exports retires), hook beforeRaid.
- **GN_Invoice 1.2.0** : API d'exports 2.0.0 (anciens exports retires), comptes GN_Bank pour la facturation.
- **GN_Taxi 1.1.0** : Metier taxi : compagnies, courses, application lb-phone, tableau du patron, progression, API 2.0.0, version lite. 1.1.0 : menu F6 du chauffeur, vraie carte GTA, missions PNJ, avis des clients.
- **GN_MDT 1.0.0** : Premiere version : departements, fiches, code penal, rapports, prison, mandats, dispatch, RH, secours, justice, mairie, API 2.0.0, version lite.
- **GN_VehicleKeys 1.2.0** : API d'exports 2.0.0 (anciens exports retires), carte bancaire independante au serrurier.
- **GN_VehicleMenu 1.0.0** : Renommage OPW vers GN (tables, ACE, exports).

---

## GN_Customs 1.1.0 (18/10/2026)

Version de correctifs issue d'un audit complet de la ressource. Les tables se mettent à jour toutes seules au premier démarrage (migrations versionnées dans `gn_customs_schema`).

### Changements visibles en jeu

**Atelier**
- Hors mode mécanicien, seul le **propriétaire** d'un véhicule possédé peut le customiser (*Paramètres > Propriétaire uniquement*, activé par défaut).
- Une plaque recopiée sur un autre véhicule est refusée (le modèle enregistré doit correspondre).
- Les réparations se paient au prix des dégâts **au moment de payer**.
- Payer avec le compte de son entreprise demande désormais le grade de gestion d'un menu patron ou le droit **Retrait** (sans menu patron : le plus haut grade du métier seulement).
- Carte refusée faute d'argent : le message indique « fonds insuffisants ».

**Factures du mécanicien**
- Le client peut payer **par carte** (choix de la carte et code PIN).
- Échap ou la croix ne refusent plus la facture : seul le bouton « Refuser » la refuse.
- Le mécanicien n'est plus bloqué quand son client se déconnecte pendant une facture.
- La facture au compte de l'entreprise suit la règle de dépense ci-dessus ; elle est désactivée par défaut dans les nouveaux ateliers.
- GN Invoice : une facture payée après la fermeture de l'atelier, ou après un redémarrage, est appliquée au véhicule ; si c'est impossible, le client est remboursé. Le mode « Facturer après » est réservé au propriétaire du véhicule.

**Menu patron**
- **Recrutement par invitation** : le joueur accepte ou refuse l'offre d'embauche (45 s).
- Plafonds sur 24 h : primes (100 000 $ par défaut) et retraits du coffre (réglable, sans limite par défaut).
- Statistiques justes sur 7 / 30 / 90 jours, ventes payées par une société comprises ; un bandeau signale une période trop chargée.
- Paiements par carte comptés avec la banque.
- Codes promo : 5 caractères minimum pour un nouveau code, remise plafonnable par l'admin, l'auteur d'un code ne peut ni se le réserver ni l'utiliser.

**Menu métier (F6)**
- Fourrière sans GN_Garage : les véhicules créés par un script (location, service) ne sont plus supprimés, seulement la circulation PNJ.
- Une facture GN Invoice par minute et par client.

**Administration**
- Nouveaux réglages : Propriétaire uniquement, Remise maximale des codes promo, Primes sur 24 h, Retraits sur 24 h, Fourrière : véhicules de script.
- Masquage HUD : seules les ressources et events autorisés (`Config.HudActionResources` / `Config.HudActionEvents` dans `config/server.lua`) sont acceptés.
- Logos et images d'atelier en `https` uniquement ; une image qui ne charge pas affiche l'icône de l'atelier.
- Journal : nouvelles actions « Facture remboursée » et « Remboursement impossible ».

### Sécurité et fiabilité

- Son moteur, stance, anti-lag et chargement de dépanneuse ne peuvent plus être posés par un client modifié.
- Listes de modèles autorisés / interdits, dépanneuse et valeur du véhicule fonctionnent pour tous les modèles (hash normalisés).
- Classe du véhicule fixée par modèle (annonces contradictoires ignorées et tracées).
- Codes promo : une seule réponse pour tout code refusé, vérification limitée (6 essais / 15 s), limite par joueur atomique.
- Ventes enregistrées dans une table dédiée `gn_customs_sales`, jamais purgée et indépendante des journaux.
- Colonne `payment` élargie : les ventes payées par une société sont de nouveau journalisées.
- Purge des journaux par lots, index ajoutés pour le menu patron.
- Remboursement ligne par ligne si un élément ne peut pas être enregistré ; plus aucun remboursement sur un autre compte que celui débité.

### À faire avant de mettre à jour

1. Si vous masquez des HUD d'autres ressources que `hud`, `gn_minimap` ou `GN_Hud`, ajoutez-les dans `Config.HudActionResources` : sinon ces actions sont retirées au démarrage.
2. Remplacez les logos et images en `http://` par des adresses `https://`.
3. Vérifiez *Paramètres > Propriétaire uniquement* selon votre usage (véhicules partagés entre joueurs).

---

## GN_Dealership 1.1.0 (18/10/2026)

Version de correctifs issue d'un audit complet de la ressource. Nécessite **GN_Bridge 1.0.1**. La migration `003_reliability` s'applique au premier démarrage (nouvelles colonnes et tables, index).

### Changements visibles en jeu

**Clients**
- Promotions, codes promo et remises ne font plus descendre un véhicule sous **50 % de son prix** (`sales.minNetPercent`) : plus de véhicule gratuit.
- Prix augmenté entre l'affichage et l'achat (promotion terminée, prix modifié) : achat refusé avec « Le prix a changé », nouveau prix affiché, confirmation à refaire.
- Réessayer après un échec (fonds insuffisants, facture refusée…) fonctionne : la fenêtre ne reste plus bloquée sur « en attente de paiement ».
- Solde affiché à jour à l'étape de paiement.
- Factures de vente : à payer sous **48 h** (`sales.invoiceValidityHours`), sinon la vente est annulée et tout est libéré ; **2 factures en attente** au maximum par joueur.
- Reprise d'un véhicule acheté en concession : possible après **24 h** (`tradein.minOwnedHours`), jamais plus chère que le prix payé × coefficient de reprise.
- Commandes hors stock : à finaliser sous **7 jours** (`stock.orderReadyDays`), sinon annulées et remboursées ; plus de commande seul en mode vendeur obligatoire ni hors des horaires ; acompte payé avec un compte accepté par la concession.
- Essais routiers : caution remboursée sur le compte qui l'a payée, pires dégâts de l'essai retenus (réparer avant de rendre ne sert plus à rien), retour dans l'instance d'origine, délai entre deux essais conservé au redémarrage.
- Remboursement ou excédent de reprise que la société ne peut pas payer : « versement en attente », versé automatiquement dès que son compte le permet.

**Vendeurs**
- Validité d'un devis limitée au réglage de la concession.
- Devis remisé refusé à la signature si le vendeur a perdu le droit d'accorder cette remise.
- Remises répétées au même client signalées dans le journal.

**Patrons**
- Promotion en montant fixe limitée comme une promotion en pourcentage (une promotion « tout gratuit » est refusée).
- Commissions par grade plafonnées à 20 % (`commission.maxRate`).
- Nouvelle carte « Versements en attente » dans le tableau de bord.

**Administration**
- Tableau de bord : encart « À traiter » (ventes payées non livrées, factures remboursées après livraison, contrats sans échéance, dettes des sociétés) ; derniers logs réservés à la permission « logs ».
- « Relancer la livraison » reprend à l'étape manquante, sans second véhicule ni second paiement.
- Annulation refusée pour une vente dont la facture est déjà en partie payée.
- Suppression d'une concession refusée tant qu'il reste ventes, financements, commandes ou occasions.
- Import « Remplacer » : modèles absents désactivés (jamais supprimés), import refusé si une ligne est invalide ; suppression d'un modèle encore utilisé refusée.
- Financement : « Libérer » laisse un délai de paiement ; un véhicule financé passé à un autre joueur n'est jamais saisi (contrat gelé et signalé).
- Identifiants des joueurs visibles seulement avec la permission de don de véhicule.
- Nouveaux réglages : prix plancher, validité des factures, factures en attente par joueur, délai avant reprise, délai de finalisation des commandes, commission maximale, ressources autorisées.

### Sécurité et fiabilité

- Achat puis reprise immédiate d'un véhicule bon marché avec options d'usine : la boucle qui créait de l'argent est fermée.
- Livraison reprenable étape par étape ; client remboursé si la livraison échoue avant l'inscription du véhicule.
- Aucun versement d'une société sans débit (dettes `gn_dealership_debts`) ; grand livre de tous les mouvements (`gn_dealership_ledger`).
- Un devis ou une commande ne donne lieu qu'à une seule vente ; prélèvements et remboursement anticipé ne se chevauchent plus.
- Plaques personnalisées réservées de façon atomique et persistante ; aucun doublon de plaque, y compris sous QBCore.
- Stock jamais réécrit depuis le cache (plus de survente).
- Les joueurs ne peuvent plus modifier les fiches du catalogue (stats, énergie) depuis l'aperçu.
- Table ESX `vehicles` : seules les lignes créées par la concession sont modifiées, jamais sous QBCore.
- Codes promo : même réponse pour tout code refusé, 10 essais ratés par 10 minutes.
- Recherches et requêtes de plaques indexées ; liste des reprises en 4 requêtes ; plus de rechargement des véhicules d'exposition à chaque vente.

### À faire avant de mettre à jour

1. Mettre à jour **GN_Bridge en 1.0.1** en même temps.
2. Ajouter dans *Paramètres › Intégrations › Ressources autorisées* (groupe racine) les scripts qui appellent `GiveVehicle` ou `GeneratePlate` : sinon ils sont refusés.
3. Vérifier la console au premier démarrage : `migration 003_reliability appliquee`.

---

## GN_Bridge 1.0.1 (18/10/2026)

- Permissions : un administrateur qui n'est pas du groupe racine ne peut plus modifier ni supprimer un groupe dont les droits dépassent les siens.
- Les codes d'erreur d'une ressource ne sont plus modifiés par le module de permissions.
