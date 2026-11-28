# Changelog

Toutes les évolutions notables de Transports IDF. Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/),
numérotation [SemVer](https://semver.org/lang/fr/).

## [Non publié]

### Corrigé

- Automatisation d'exemple : plus de condition « jour travaillé » (`binary_sensor.workday_sensor`). Elle bloquait les trajets réglés aussi le week-end ou les jours fériés ; les jours viennent déjà du trajet.

## [1.1.0b13] - 2026-11-27

Pré-version de test.

### Modifié

- Notifications : chaque lieu est nommé une fois, là où on y va. « Pars de <départ> », « 🚶 8 min jusqu'à <gare> », « 8 h 39 RER B → <gare d'arrivée> (9 h 05) » (la gare de départ n'est plus répétée), « ⏸ 5 min, reprise 8 h 25 » et, pour finir, « 🚶 5 min → <destination> ».

## [1.1.0b12] - 2026-11-26

Pré-version de test.

### Modifié

- Notifications plus courtes : l'itinéraire détaillé n'a plus de lignes « Départ / Arrivée » ni de lieux répétés (« 🚶 5 min » puis « 8 h 07 Bus 192 Les Blagis → … » ; une correspondance au même arrêt ne le renomme pas).
- Événement : le conseil porte `duree_min` et `parcours` (lignes et correspondances, sans la durée).
- Automatisation d'exemple : « pars à » et « nouvelle prévision » commencent par « Arrivée 9 h 11 (58 min) · lignes · direct » (ou « Arrivée 9 h 16 (+5 min) » en retard) et ne répètent plus l'arrivée en pied ; l'itinéraire de rechange donne ses heures de départ et d'arrivée.

## [1.1.0b11] - 2026-11-25

Pré-version de test.

### Ajouté

- Carte, trajet à étapes : sous les départs prévus, une ligne « maintenant, sans les étapes » (en partant maintenant, tout droit vers la destination).

### Corrigé

- Trajet à étapes, départs « au départ de maintenant » (carte) : on garde les horaires du jour quand ils partent plus tard, au lieu de partir tout de suite pour attendre des heures à une étape (durée affichée de 21 h 46 la nuit).
- Carte : l'écart avec l'itinéraire préféré est une différence d'heure d'arrivée ; il s'affiche « arrivée 7 min plus tard / plus tôt » au lieu de « 7 min plus long / plus rapide » (faux quand les départs diffèrent).

## [1.1.0b10] - 2026-11-24

Pré-version de test.

### Ajouté

- Suivi du trajet après le rappel « pars à … » : le départ est alors supposé respecté et figé. En route, l'arrivée est recalculée depuis ce départ quand les perturbations changent (toutes les 6 min tant qu'une perturbation est en cours), et chaque nouvelle prévision est annoncée (nouveau type d'événement `prevision`, champ `en_route`).
- La veille dure jusqu'à l'arrivée prévue + 15 min.
- Trajet : les zones de Home Assistant (la maison comprise) sont proposées comme destination ou étape, après les lieux trouvés. Un trajet peut donc partir d'un lieu et arriver à la maison.

### Modifié

- Avant le départ : une perturbation qui demande de partir avant maintenant donne une alerte (départ dès que possible, retard prévu) ; un départ à avancer d'au moins 3 min et encore à venir reste conseillé ; une perturbation qui disparaît recale le départ sans rien dire.
- Sans conseil antérieur (redémarrage de Home Assistant pendant la veille), un départ déjà passé est supposé respecté.
- Automatisation d'exemple : titre « 🔄 … : nouvelle prévision », plus de « pars à … » une fois en route.

## [1.1.0b9] - 2026-11-24

Pré-version de test.

### Ajouté

- Chaque alerte indique l'arrivée prévue, ou le retard prévu à la destination et aux étapes (événement : `arrivee_prevue`, `ecarts`).

### Modifié

- Le rappel ne conseille plus un départ déjà passé : si une perturbation demande de partir avant maintenant, il part de maintenant (retard prévu, une alerte) au lieu de conseiller un départ à avancer impossible. Un départ conseillé dont l'heure est passée reste figé.

## [1.1.0b8] - 2026-11-24

Pré-version de test.

### Ajouté

- Rappel « pars à … » 10 minutes avant le départ conseillé (nouveau type d'événement `rappel_depart`, une fois par veille), affiché par l'automatisation d'exemple.

## [1.1.0b7] - 2026-11-24

Pré-version de test.

### Corrigé

- Trajet à heure d'arrivée : une fois le départ conseillé passé, le rappel passait « en retard » (et l'alerte partait) s'il ne restait plus de départ à l'heure, alors que la personne était peut-être partie. Le rappel reste sur le départ conseillé.

## [1.1.0b6] - 2026-11-24

Pré-version de test.

### Corrigé

- Trajet à étapes tenable : il passait « en retard » (et l'alerte partait) deux minutes après chaque départ planifié, l'intégration recalculant au départ de maintenant sans savoir si la personne était partie. Le rappel garde le départ planifié ; seule une borne intenable dès la planification, ou une perturbation, déclenche l'alerte.

## [1.1.0b5] - 2026-11-24

Pré-version de test.

### Corrigé

- Trajet à étapes en retard : la notification disait « arrivée à <heure du départ planifié> impossible ». L'événement d'alerte porte maintenant l'heure visée à la destination et les écarts (« École 22 h 05 (+5 min) ») ; l'automatisation d'exemple les affiche (à reprendre dans la tienne).
- Carte : heures de chaque point d'un trajet à étapes, écarts en rouge ; « N étapes » dans l'en-tête du trajet.
- Trajet en retard : la mise à jour suivant l'alerte plantait, les trajets devenaient indisponibles et disparaissaient de la carte. L'alerte n'est plus renvoyée tant que le retard dure.

## [1.1.0b4] - 2026-11-13

Pré-version de test : les trajets à étapes sont calculés.

### Ajouté

- Calcul des trajets à étapes : heure de départ planifiée (départ le plus tard possible, puis enchaînement sans attente inutile ; « à partir de » tenu par une attente, « avant » pouvant être manqué), vérifiée tronçon par tronçon avec PRIM (lignes habituelles de chaque tronçon). Borne intenable : rien n'est sauté ni raccourci, retard le plus petit possible, point bloquant indiqué. Étapes retirées les jours où elles n'ont pas lieu.
- Capteur du trajet : heures et écarts à chaque point (« horaires », « possible ») ; rappel « École 8 h 35 (+5 min) » sur la carte ; écarts dans les alertes.
- Perturbations surveillées sur tous les tronçons du trajet.

### Modifié

- Les trajets à au plus une étape, sans fenêtre « entre » ou « à partir de » à la destination, gardent le calcul précédent.

## [1.1.0b3] - 2026-11-12

Pré-version de test.

### Corrigé

- Plans de ligne et cartes de trajet : un tronçon coupé est en pointillés de bout en bout, ses arrêts grisés (seuls ses bouts étaient marqués). Le calcul suit le réseau de la ligne d'arrêt en arrêt, voies parallèles comprises, sans déborder sur les branches.
- Arrêts non desservis : petits ronds grisés, la ligne en pointillés jusqu'aux arrêts voisins.
- Terminus au bout d'un tronçon coupé (plus aucun train) grisé ; les autres bouts restent desservis.
- Plans de ligne sans trous, arrêts posés sur la ligne (et non au centre de leur zone d'arrêt).

### Modifié

- Travaux du soir : la coupure commence à l'heure du premier « dernier départ » annoncé dans le texte, PRIM faisant souvent commencer la période à 23 h (choix provisoire).

## [1.1.0b2] - 2026-11-12

Pré-version de test, comme la 1.1.0b1. Corrections de l'info trafic vérifiées sur un instantané de tout le réseau.

### Ajouté

- Plan d'une ligne : le sens des arrêts non desservis est indiqué au survol (« non desservi direction … »).

### Corrigé

- Gares sautées par des trains « passants » (RER C, bus déviés) : trafic perturbé et non interrompu ; ce sont les gares entre les deux voisines citées qui sont marquées, plus les voisines elles-mêmes.
- Arrêts non desservis : « trafic perturbé » pour la ligne (elle roule), « trafic interrompu » pour un trajet qui monte ou descend à l'un d'eux. Avant, la même situation était rouge ou orange selon le transporteur.
- Travaux du soir des RER et Transilien publiés « perturbée » mais annonçant le trafic interrompu : « trafic interrompu » pendant leurs créneaux.
- Un même texte publié en plusieurs perturbations n'est affiché qu'une fois, avec tout ce qu'elles citent.
- Arrêt non desservi marqué sur le plan même quand son nom diffère de celui du message (« Saint-Michel » / « Saint-Michel Notre-Dame ») ou quand le message cite un quai.
- Pointillés (marche, tronçon interrompu) et arrêts non desservis lisibles en thème sombre : gris foncé cerclé de blanc.
- Ancien trajet enregistré sans rechoisir son itinéraire : départ habituel, durée et résumé de la carte conservés.

## [1.1.0b1] - 2026-11-12

Pré-version de test : à installer à la place de la 1.0.0, retour possible à la 1.0.0 (les trajets restent lisibles par elle).

### Ajouté

- Trajets à étapes : un trajet est une suite de points (départ, étapes, destination). Pour chacun : façon d'y aller (transports, à pied, à vélo, en voiture), fenêtres d'arrivée et de départ (à partir de, avant, entre), temps minimum sur place, jours de l'étape, itinéraire habituel du tronçon en transports (ou « le plus rapide à chaque fois »).
- Formulaire des trajets en menu (ajouter, modifier, supprimer, déplacer une étape ; nom, personne, jours ; terminer), avec le résumé du trajet en tête, mis à jour à chaque changement.
- Intégration continue : bouton « Run workflow » (lancement manuel des tests et de la validation).

### Modifié

- Les trajets existants sont repris au démarrage : le détour devient l'étape 1, son heure imposée une arrivée « à » cette heure.

### Limites connues

- Le calcul des horaires ne tient compte que de la première étape (plusieurs étapes : prochaine pré-version).

### Corrigé

- Carte d'un trajet avec détour : le chemin jusqu'au détour (à pied, à vélo ou en voiture) est dessiné ; seule la suite après le détour l'était.
- Cartes : une ligne avec des arrêts non desservis n'est plus dessinée entièrement en pointillés. Les arrêts non desservis sont marqués (rond gris, nom au survol) et la ligne reste pleine ; seule une interruption coupe la ligne (en entier, ou entre les arrêts cités).
- Erreur « binary_sensor.workday_sensor … missing or not currently available » au démarrage : Workday n'est plus interrogé avant d'être chargé (jours fériés tirés du calendrier français en attendant).

## [1.0.0] - 2026-11-10

Première version distribuée par HACS (dépôt personnalisé). Aucun changement de fonctionnement par rapport à la 0.10.9.

### Ajouté

- Intégration continue GitHub Actions : ruff et tests à chaque push, hassfest et validation HACS.
- hacs.json : installation et mises à jour par HACS.
- Modèles d'issues « Signaler un problème » et « Proposer une amélioration ».
- Automatisation d'alertes de trajet en exemple (`examples/`).

### Modifié

- manifest.json : documentation et suivi des problèmes sur le dépôt, codeowners.
- README : installation par HACS.

## [0.10.9] - 2026-11-09

### Ajouté

- Arrêts préférés : clic sur le logo d'une ligne pour afficher son tracé sous l'arrêt.

### Corrigé

- Faux « quota PRIM atteint » au démarrage : requêtes espacées, refus 429 réessayés, message « trop de requêtes (429) ».

## [0.10.8] - 2026-11-09

### Corrigé

- Plan d'une ligne : formes redécoupées aux arrêts, un seul tracé par portion entre deux arrêts voisins (plus de doublons ni de bouts sans arrêt) ; calcul hors de la boucle de Home Assistant.
- Carte d'un trajet : si le tracé PRIM reste douteux, plus court chemin sur le plan de la ligne, d'arrêt desservi en arrêt desservi.

## [0.10.7] - 2026-11-09

*Livraison non fonctionnelle (plans épais et dédoublés, une forme par variante de parcours) : version restée sur `dev`, non publiée sur `master`.*

### Ajouté

- Plan d'une ligne : tracé du jeu de données open data IDFM « Tracés des lignes de transport en commun » (sans clé, seul le numéro de ligne est envoyé) ; sert aussi de secours aux cartes de trajet.

## [0.10.6] - 2026-11-09

*Archive non conservée : son contenu est inclus dans la 0.10.7.*

### Corrigé

- Recalage du tracé d'une section analysé sur de vraies réponses PRIM : entre deux arrêts consécutifs, le plus court morceau du tracé qui les relie, où qu'il soit.
- Constat : PRIM ne fournit aucun tracé de ligne ni de parcours.

## [0.10.5] - 2026-11-09

*Archive non conservée : son contenu est inclus dans la 0.10.7.*

### Corrigé

- Détection des allers-retours d'un tracé par segments (tracés PRIM peu denses).

## [0.10.4] - 2026-11-09

*Archive non conservée : son contenu est inclus dans la 0.10.7.*

### Ajouté

- Plan d'une ligne : tracés des parcours de la ligne quand PRIM ne fournit pas celui de la ligne.

## [0.10.3] - 2026-11-09

*Livraison non fonctionnelle (tracé toujours faux sur une ligne de RER à branches) : version restée sur `dev`, non publiée sur `master`.*

### Corrigé

- Aller-retour sur une autre branche coupé entre deux arrêts ; à défaut, morceau du tracé de la ligne (jamais de ligne droite).

## [0.10.2] - 2026-11-08

*Archive non conservée : son contenu est inclus dans la 0.10.3.*

### Corrigé

- Carte d'un trajet : premier recalage du tracé d'une ligne de RER à branches sur les arrêts desservis (morceaux invraisemblables remplacés par une ligne droite, approche abandonnée).

## [0.10.1] - 2026-11-08

*Livraison non fonctionnelle (archive livrée mal formée : dossier custom_components/ et fichiers annexes à la racine) : version restée sur `dev`, non publiée sur `master`.*

### Ajouté

- Portion interrompue d'une ligne en pointillés gris (plan de ligne et cartes de trajet).

### Modifié

- Fond CARTO Voyager partout, atténué en thème sombre ; cartes sur toute la largeur.
- Lien « itinéraire à pied détaillé » retiré.

### Corrigé

- Info trafic : bus à nom long alignés sur les autres colonnes.

## [0.10.0] - 2026-11-08

### Ajouté

- Sous-entrée « Ligne » (« Ajouter une ligne ») ; les anciennes lignes d'intérêt sont reprises automatiquement.
- « Voir le trajet sur la carte » et « Voir le plan de la ligne » (service plan_ligne).

### Modifié

- Durées d'1 h ou plus affichées « 1 h 06 ».
- Info trafic en tableau aligné ; titre « Arrêts préférés ».
- Clic sur le temps de marche pour la carte (plus de logos 🗺️) ; une seule croix dans la recherche.

## [0.9.5] - 2026-11-07

### Modifié

- Tuiles CARTO à l'adresse documentée (rastertiles), repli automatique sur l'ancienne adresse.

## [0.9.4] - 2026-11-07

### Corrigé

- Tuiles OpenStreetMap refusées (403) : l'adresse de Home Assistant est envoyée (referrerPolicy).
- Éditeur : le capteur Info trafic n'est plus proposé parmi les arrêts.
- Info trafic : messages d'une ligne repliés à l'ouverture.

## [0.9.3] - 2026-11-07

*Livraison non fonctionnelle (tuiles OpenStreetMap refusées (403)) : version restée sur `dev`, non publiée sur `master`.*

### Ajouté

- Clé CARTO facultative dans les réglages ; fond OpenStreetMap par défaut, assombri en thème sombre.
- Itinéraires en temps réel (data_freshness=realtime).

### Modifié

- Éditeur de la carte refait (3 sections, interrupteurs « Masquer … »).
- Carte à pied sur toute la largeur.

### Corrigé

- Messages d'autres lignes desservant les mêmes arrêts écartés.
- Messages « en direction de X » gardés seulement pour une étape vers X.

## [0.9.2] - 2026-11-06

*Livraison non fonctionnelle (cartes toujours sans fond) : version restée sur `dev`, non publiée sur `master`.*

### Ajouté

- Formulaires : pictogrammes [RER] [TRAIN] [M] [TRAM] [BUS] ; « inclure les jours fériés ».
- « Calcul impossible » : cause affichée et journalisée.

### Modifié

- Recherche : un seul sélecteur jour + heure.
- Messages gardés selon le sens de l'étape.

## [0.9.1] - 2026-11-06

*Livraison non fonctionnelle (cartes sans fond (CARTO exige désormais une clé)) : version restée sur `dev`, non publiée sur `master`.*

### Corrigé

- Faux « en retard » le matin : le rappel retient tout départ qui arrive encore à l'heure.

## [0.9.0] - 2026-11-06

*Archive non conservée : son contenu est inclus dans la 0.9.1.*

### Ajouté

- Logo Île-de-France Mobilités (dossier brand/).
- Formulaire de trajet : un seul champ « Départ », « Partir à / Arriver à », option jours fériés, étape « Itinéraire habituel » avec « Autre » pour saisir ses lignes.
- Carte : grille alignée de l'info trafic, carte du trajet à pied avec son tracé (Leaflet embarqué).
- Clic sur un logo de ligne du résumé : message affiché sous l'étape concernée.

### Modifié

- Veille d'un trajet fixée à 60 min.
- Messages filtrés sur la portion empruntée et l'heure du trajet, dédoublonnés ; ascenseurs regroupés.
- Exemples des formulaires et tests sans lien avec un trajet réel.

## [0.8.1] - 2026-11-04

### Corrigé

- Le message d'une ligne perturbée s'affiche sous le résumé, la proposition ou l'étape cliquée, et non partout.

## [0.8.0] - 2026-11-04

### Ajouté

- Jours du trajet : veille, alertes et trajet nominal seulement ces jours-là.
- Détour avant les transports (adresse, mode, temps sur place, heure imposée, jours).
- Trajet nominal du jour, comparé aux itinéraires du moment.

### Modifié

- Itinéraires toujours calculés au départ de maintenant.
- Info trafic en bas de la carte.

## [0.7.1] - 2026-11-04

### Ajouté

- Écart affiché entre propositions (« part 5 min plus tard », « 3 min plus rapide »).

### Modifié

- Pictogramme « temps réel » redessiné.

## [0.7.0] - 2026-11-04

### Modifié

- Itinéraires proposés sans intitulé.
- Rame dessinée sans fond.
- Pictogramme « temps réel » sur les passages.

## [0.6.0] - 2026-11-03

### Ajouté

- Prochains départs d'un trajet.
- Panneau de sortie à l'arrivée.
- Voie et mission des RER.

## [0.5.1] - 2026-11-03

### Ajouté

- Sortie conseillée (numéro et nom) d'après le référentiel IDFM des accès : la plus proche de la fin du trajet à pied.
- Mise à jour mensuelle des deux jeux de données (la copie livrée sert de secours).

## [0.5.0] - 2026-11-03

### Ajouté

- Position conseillée dans la rame (voiture, avant / milieu / arrière) pour chaque correspondance, d'après le jeu de données RATP « Positionnement dans la rame », livré avec l'intégration.

## [0.4.0] - 2026-11-03

### Ajouté

- Options : zone de départ, marge « en se pressant », nombre de passages, rafraîchissement jour / nuit, messages d'information ignorés.
- Lignes d'intérêt suivies dans l'info trafic.
- Carte en 4 sections repliables (recherche, trajets, info trafic, arrêts).

## [0.3.0] - 2026-11-02

### Ajouté

- Service partir_maintenant : itinéraires d'un trajet au départ de maintenant, marche comprise.
- Carte : itinéraires proposés sous chaque trajet.

## [0.2.0] - 2026-11-02

### Ajouté

- Configuration par l'interface (jeton PRIM, zone de départ), sous-entrées « Arrêt » et « Trajet ».
- Capteur « Prochain départ atteignable » par arrêt (passages SIRI Lite, temps de marche, marge).
- Capteur binaire « Perturbation » par trajet (perturbations des lignes de l'itinéraire).
- Carte de tableau de bord : prochains passages et trajets.

## [0.1.x] - 2026-11-02

*Archive non conservée : son contenu est inclus dans la 0.2.0.*

### Ajouté

- Première intégration Home Assistant pour PRIM (Île-de-France Mobilités), configurée par l'interface avec un jeton PRIM.
- Sous-entrées « Arrêt » (prochains passages, SIRI Lite) et « Trajet » (itinéraire Navitia, perturbations).
- Carte de tableau de bord Transports IDF.
