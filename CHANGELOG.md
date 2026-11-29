# Changelog

Toutes les évolutions notables de Transports IDF. Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/),
numérotation [SemVer](https://semver.org/lang/fr/).

## [Non publié]

## [1.1.0] - 2026-11-29

Trajets à étapes, suivi du trajet jusqu'à l'arrivée, notifications revues. À installer à la place de la 1.0.0 : les trajets existants sont repris tels quels. Reprends ton automatisation d'alertes à partir de `examples/transports-alertes-de-trajet.yaml`.

### Ajouté

- Trajets à étapes : un trajet est une suite de points (départ, étapes, destination). Pour chacun : façon d'y aller (transports, à pied, à vélo, en voiture), fenêtres d'arrivée et de départ (à partir de, avant, entre), temps minimum sur place, jours de l'étape, itinéraire habituel du tronçon en transports (ou « le plus rapide à chaque fois »). Les zones de Home Assistant (la maison comprise) peuvent servir de destination ou d'étape : un trajet peut partir d'un lieu et arriver à la maison.
- Formulaire des trajets en menu (ajouter, modifier, supprimer, déplacer une étape ; nom, personne, jours ; terminer), avec le résumé du trajet en tête.
- Calcul des trajets à étapes : départ planifié le plus tard possible, enchaînement sans attente inutile, vérifié tronçon par tronçon avec PRIM. Borne intenable : rien n'est sauté ni raccourci, retard le plus petit possible, point bloquant indiqué. Perturbations surveillées sur tous les tronçons.
- Capteur du trajet : heures et écarts à chaque point (`horaires`, `possible`). Carte : heures de chaque point, écarts en rouge, « N étapes » dans l'en-tête ; sous les départs prévus, une ligne « maintenant, sans les étapes ».
- Rappel « pars à … » 10 min avant le départ conseillé (événement `rappel_depart`).
- Suivi du trajet après le rappel : le départ est supposé respecté ; en route, l'arrivée est recalculée quand les perturbations changent et chaque nouvelle prévision est annoncée (événement `prevision`, champ `en_route`). La veille dure jusqu'à l'arrivée prévue + 15 min.
- Chaque alerte indique l'arrivée prévue, ou le retard prévu à la destination et aux étapes (`arrivee_prevue`, `ecarts`) ; le conseil porte `duree_min` et `parcours`.
- Plan d'une ligne : sens des arrêts non desservis au survol.
- Intégration continue : bouton « Run workflow ».

### Modifié

- Avant le départ : une perturbation qui demande de partir avant maintenant donne une alerte (départ dès que possible, retard prévu) ; un départ à avancer d'au moins 3 min et encore à venir reste conseillé ; une perturbation qui disparaît recale le départ sans rien dire. Un départ passé n'est jamais conseillé, et l'heure qui passe seule ne déclenche pas d'alerte.
- Notifications plus courtes : « Arrivée 9 h 11 (58 min) · lignes · direct » en tête ; chaque lieu nommé une fois, là où on y va (« Pars de … », « 🚶 8 min jusqu'à <gare> », « 8 h 39 RER B → <gare> (9 h 05) », « 🚶 5 min → <destination> ») ; plus de lignes « Départ / Arrivée » ni d'arrivée répétée en pied.
- Automatisation d'exemple : nouveaux types (« 🚶 pars à », « 🔄 nouvelle prévision »), plus de « pars à … » une fois en route, itinéraire de rechange avec ses heures, plus de condition « jour travaillé » (les jours viennent du trajet, jours fériés compris ou non).
- Carte : l'écart avec l'itinéraire préféré s'affiche « arrivée N min plus tard / plus tôt ».
- Les trajets existants sont repris au démarrage : le détour devient l'étape 1, son heure imposée une arrivée « à » cette heure. Les trajets à au plus une étape, sans fenêtre « entre » ou « à partir de » à la destination, gardent le calcul de la 1.0.0.
- Travaux du soir : la coupure commence à l'heure du premier « dernier départ » annoncé dans le texte.

### Corrigé

- Info trafic, vérifiée sur un instantané de tout le réseau : gares sautées par des trains « passants » (trafic perturbé, gares concernées marquées) ; arrêts non desservis (« perturbé » pour la ligne, « interrompu » pour un trajet qui y monte ou descend) ; travaux du soir annonçant le trafic interrompu ; un même texte publié plusieurs fois affiché une seule fois ; arrêt non desservi reconnu malgré un nom différent ou un quai cité.
- Plans de ligne et cartes de trajet : tronçon coupé en pointillés de bout en bout (voies parallèles comprises, sans déborder sur les branches), arrêts non desservis en petits ronds gris, terminus coupé grisé, plans sans trous, arrêts posés sur la ligne, lisibles en thème sombre ; chemin jusqu'au détour dessiné.
- Ancien trajet enregistré sans rechoisir son itinéraire : départ habituel, durée et résumé conservés.
- Erreur « binary_sensor.workday_sensor … missing » au démarrage : Workday n'est plus interrogé avant d'être chargé.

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
