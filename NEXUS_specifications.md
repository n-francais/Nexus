# NEXUS --- Cahier des spécifications fonctionnelles et techniques

**Version :** 1.0\
**Type :** Musée virtuel 3D et plateforme d'expositions numériques\
**Statut :** Spécification initiale\
**Objectif :** Portfolio développeuse --- démonstrateur de produit
numérique immersif

------------------------------------------------------------------------

## 1. Vision du produit

NEXUS est un musée numérique accessible depuis un navigateur. Les
visiteurs explorent des expositions dans des espaces 3D, découvrent des
œuvres et consultent des contenus éditoriaux associés.

Le projet doit associer deux expériences complémentaires : - une
**expérience immersive** pour le visiteur, avec navigation dans des
galeries virtuelles ; - un **espace de gestion** permettant à un
administrateur ou commissaire d'exposition de créer des salles, déposer
des œuvres et organiser des parcours.

NEXUS ne doit pas être uniquement une scène 3D spectaculaire. Il doit
démontrer une application complète : gestion de contenu, navigation,
interaction, accessibilité, performances 3D et administration.

### Proposition de valeur

-   Visiter des expositions sans contrainte géographique.
-   Découvrir des œuvres dans un environnement scénographié.
-   Suivre des parcours thématiques ou personnalisés.
-   Consulter des informations détaillées sans quitter l'expérience.
-   Permettre à des créateurs ou curateurs de composer leurs propres
    expositions.

### Public cible

-   Passionnés d'art et de culture.
-   Artistes et photographes.
-   Écoles et institutions culturelles.
-   Commissaires d'exposition indépendants.
-   Utilisateurs souhaitant découvrir des collections numériques.

### Principes d'expérience

1.  **Immersion :** un espace cohérent, esthétique et agréable à
    parcourir.
2.  **Découverte :** les œuvres sont au centre de l'expérience.
3.  **Fluidité :** la navigation doit rester compréhensible.
4.  **Accessibilité :** une alternative 2D doit être disponible.
5.  **Performance :** l'expérience doit fonctionner sur des machines
    courantes, avec un mode allégé.

------------------------------------------------------------------------

## 2. Périmètre fonctionnel

### 2.1 Fonctionnalités du MVP

  -----------------------------------------------------------------------
  ID                Fonctionnalité    Description       Priorité
  ----------------- ----------------- ----------------- -----------------
  F01               Accueil du musée  Présenter les     Must
                                      expositions       
                                      disponibles       

  F02               Catalogue         Lister et filtrer Must
                                      les expositions   

  F03               Visite 3D         Explorer une      Must
                                      galerie virtuelle 

  F04               Navigation        Se déplacer et    Must
                                      orienter la       
                                      caméra            

  F05               Interaction avec  Sélectionner une  Must
                    les œuvres        œuvre dans la     
                                      salle             

  F06               Fiche d'œuvre     Afficher titre,   Must
                                      auteur, date,     
                                      description et    
                                      visuel            

  F07               Parcours guidé    Suivre un ordre   Should
                                      de visite défini  

  F08               Mode 2D           Parcourir les     Must
                    accessible        œuvres sans scène 
                                      3D                

  F09               Administration    Créer une         Should
                                      exposition et     
                                      gérer ses œuvres  

  F10               Sauvegarde de     Retrouver sa      Could
                    progression       dernière salle ou 
                                      son parcours      

  F11               Favoris           Enregistrer des   Could
                                      œuvres            

  F12               Statistiques de   Mesurer les       Could
                    visite            consultations de  
                                      façon             
                                      respectueuse de   
                                      la vie privée     
  -----------------------------------------------------------------------

**Périmètre recommandé :** une exposition, une salle 3D, quelques
œuvres, des fiches interactives, une visite guidée simple et un
catalogue 2D. L'administration peut être développée dans un second lot.

### 2.2 Hors périmètre initial

-   Reproduction photoréaliste d'un musée physique.
-   Réalité virtuelle avec casque.
-   Multi-joueur et avatars en temps réel.
-   Vente d'œuvres ou enchères.
-   Streaming vidéo complexe.
-   Outils de modélisation 3D intégrés.

------------------------------------------------------------------------

## 3. Parcours utilisateur principal

### Parcours A --- Découvrir une exposition

1.  Le visiteur arrive sur la page d'accueil.
2.  Il consulte les expositions disponibles.
3.  Il ouvre la présentation d'une exposition.
4.  Il choisit « Visiter en 3D » ou « Visiter en mode 2D ».
5.  En mode 3D, une courte aide explique les commandes.
6.  Il se déplace dans la galerie.
7.  Il approche ou sélectionne une œuvre.
8.  Une fiche contextuelle apparaît.
9.  Il ferme la fiche et reprend sa visite.
10. Il peut quitter la salle ou passer à l'œuvre suivante.

### Parcours B --- Visite guidée

1.  Le visiteur sélectionne un parcours.
2.  NEXUS met en évidence la première œuvre.
3.  Un panneau présente le contexte et les informations utiles.
4.  Le visiteur passe à l'étape suivante.
5.  La caméra peut proposer une orientation vers l'œuvre suivante, sans
    imposer le mouvement.
6.  Le parcours se termine avec un récapitulatif des œuvres découvertes.

### Parcours C --- Créer une exposition

1.  Un administrateur se connecte.
2.  Il crée une exposition et renseigne son titre, sa description et sa
    période.
3.  Il ajoute des œuvres et leurs métadonnées.
4.  Il associe les œuvres à une salle.
5.  Il définit leur position et leur orientation.
6.  Il crée éventuellement un parcours guidé.
7.  Il prévisualise la salle.
8.  Il publie l'exposition.

------------------------------------------------------------------------

## 4. Spécifications fonctionnelles détaillées

### 4.1 Catalogue des expositions

Chaque exposition présente : - titre ; - image de couverture ; -
description courte ; - description complète ; - thème ; - dates
éventuelles ; - nombre d'œuvres ; - durée indicative si elle est
renseignée ; - statut : brouillon, publiée ou archivée.

Filtres possibles : - thème ; - période ; - artiste ; - type d'œuvre ; -
exposition en cours ou archive.

Le catalogue doit disposer d'un état vide et d'une gestion des erreurs
de chargement.

### 4.2 Galerie 3D

La scène 3D comporte : - un sol ; - des murs ; - un éclairage ; - des
cadres ou supports ; - des œuvres ; - des repères de navigation ; - des
zones de collision simples.

Pour le MVP, privilégier une galerie modulaire rectangulaire plutôt
qu'un bâtiment complexe. La qualité de l'interaction et la fluidité sont
plus importantes que le niveau de détail géométrique.

### 4.3 Navigation

Commandes desktop proposées : - `W`, `A`, `S`, `D` ou flèches :
déplacement ; - souris : orientation de la caméra ; - `Échap` : libérer
le pointeur ou fermer une fenêtre selon le contexte ; - clic sur une
œuvre : ouvrir sa fiche ; - bouton visible à l'écran : activer ou
quitter le mode visite.

Exigences : - afficher les commandes avant la première visite ; -
permettre de réafficher l'aide ; - limiter les déplacements aux zones
praticables ; - empêcher la caméra de traverser les murs ; - proposer
une vitesse réglable ou raisonnable ; - ne pas déclencher de déplacement
automatique sans action claire du visiteur.

Sur mobile : - commandes tactiles explicites ; - joystick virtuel et
zone de regard, ou mode de visite simplifié ; - détection des capacités
de l'appareil ; - bascule possible vers le mode 2D.

### 4.4 Interaction avec une œuvre

Une œuvre est sélectionnable par clic ou via une zone interactive.

Au survol : - mise en évidence visuelle discrète ; - curseur adapté ; -
indication textuelle du titre si pertinent.

À la sélection : - panneau d'information avec titre, artiste, date,
description ; - visuel en résolution adaptée ; - bouton « En savoir plus
» si un contenu complémentaire existe ; - bouton fermer clairement
identifiable.

La fiche doit rester lisible sans masquer toute la scène. Elle doit
pouvoir être utilisée au clavier et par lecteur d'écran dans la mesure
permise par la technologie retenue.

### 4.5 Parcours personnalisés

Pour le MVP, un parcours est une liste ordonnée d'œuvres d'une
exposition.

Chaque étape contient : - numéro ; - œuvre associée ; - texte de
médiation ; - durée indicative facultative ; - position ou point de vue
recommandé.

Évolutions possibles : - parcours par thème ; - parcours court ou
approfondi ; - recommandations selon les œuvres consultées ; - parcours
adapté à un public scolaire.

### 4.6 Mode 2D accessible

Le mode 2D doit donner accès à toutes les œuvres et informations
essentielles sans utiliser WebGL.

Il propose : - une liste ou grille d'œuvres ; - filtres ; - fiches
détaillées ; - parcours guidé sous forme de liste ; - navigation clavier
; - textes alternatifs pour les images.

Ce mode n'est pas une simple solution de secours : il doit constituer
une expérience de visite complète.

### 4.7 Administration des expositions

Fonctionnalités envisagées : - créer, modifier, publier et archiver une
exposition ; - ajouter, modifier et supprimer une œuvre ; - téléverser
une image ; - saisir les métadonnées ; - associer une œuvre à une salle
; - modifier sa position et son orientation ; - ordonner les œuvres d'un
parcours ; - prévisualiser avant publication.

Le positionnement 3D peut être géré dans un formulaire simple au MVP. Un
éditeur spatial avancé est une évolution ultérieure.

------------------------------------------------------------------------

## 5. Règles métier et cas limites

-   Une exposition publiée doit posséder un titre, une description et au
    moins une œuvre.
-   Une œuvre doit avoir un titre et un visuel ou un contenu alternatif
    explicite.
-   Les métadonnées d'auteur et de droits doivent être renseignées
    lorsqu'elles sont connues.
-   Une œuvre non publiée ne doit pas être visible dans le catalogue
    public.
-   Un parcours ne peut référencer que des œuvres de son exposition.
-   Une œuvre supprimée ne doit pas casser un parcours : signaler la
    référence manquante et demander une correction.
-   Si WebGL n'est pas disponible, proposer automatiquement le mode 2D.
-   Si une texture ne charge pas, afficher un visuel de remplacement.
-   Une scène ne doit pas charger toutes les images en haute résolution
    immédiatement.
-   Les mouvements de caméra doivent pouvoir être interrompus par le
    visiteur.

------------------------------------------------------------------------

## 6. Architecture technique proposée

### 6.1 Stack indicative

  -----------------------------------------------------------------------
  Couche                              Proposition
  ----------------------------------- -----------------------------------
  Front-end                           React, TypeScript, Next.js

  3D                                  Three.js

  Intégration React 3D                React Three Fiber

  Helpers 3D                          Drei

  UI                                  Tailwind CSS et composants
                                      accessibles

  Back-end                            API Next.js ou Java Spring Boot

  Base de données                     PostgreSQL

  ORM                                 Prisma si back-end TypeScript

  Stockage                            Stockage objet compatible S3

  Images 3D                           Textures optimisées, formats
                                      WebP/AVIF selon compatibilité

  Modèles 3D                          Blender, exports glTF/GLB

  Tests                               Vitest, Playwright

  Tests 3D                            Tests de logique et vérifications
                                      manuelles sur appareils cibles

  Déploiement                         Vercel + PostgreSQL et stockage
                                      externe
  -----------------------------------------------------------------------

### 6.2 Architecture logique

``` text
Navigateur
   |
   v
Application React / Next.js
   |-- Catalogue et pages éditoriales
   |-- Interface de visite
   |-- Scène Three.js / React Three Fiber
   |-- Mode 2D accessible
   |-- Administration
   |
   v
API applicative
   |-- Authentification et rôles
   |-- Expositions
   |-- Œuvres et médias
   |-- Salles et positions
   |-- Parcours guidés
   |
   +---- PostgreSQL
   |
   +---- Stockage objet (images et modèles 3D)
```

### 6.3 Organisation des modules

-   `exhibitions` : catalogue, détails et publication.
-   `artworks` : métadonnées, images et droits.
-   `gallery-engine` : création et configuration des scènes.
-   `navigation` : caméra, contrôles et collisions.
-   `interactions` : sélection des œuvres et panneaux contextuels.
-   `guided-tours` : étapes et médiation.
-   `accessibility` : mode 2D, commandes clavier et préférences.
-   `admin` : gestion du contenu.
-   `media` : stockage et optimisation des ressources.
-   `analytics` : statistiques minimales et respectueuses de la vie
    privée, si activées.

------------------------------------------------------------------------

## 7. Conception de l'expérience 3D

### 7.1 Scène et coordonnées

Définir une convention de coordonnées unique : - axe X : largeur de la
salle ; - axe Y : hauteur ; - axe Z : profondeur.

Les dimensions de la salle doivent être centralisées dans une
configuration afin d'éviter les valeurs dispersées dans le code.

### 7.2 Représentation d'une œuvre

Chaque œuvre exposée possède une représentation dans la scène : -
identifiant de l'œuvre ; - position ; - rotation ; - largeur et hauteur
d'affichage ; - référence de texture ; - état interactif.

Les données de contenu restent dans la base. La scène consomme une
configuration de placement associée à ces données.

### 7.3 Interactions

Utiliser le raycasting de Three.js pour détecter les objets
sélectionnés.

Le système d'interaction doit : - identifier l'œuvre ciblée ; - éviter
les sélections involontaires à travers des objets opaques ; - distinguer
survol et sélection ; - transmettre l'identifiant au panneau
d'information ; - fonctionner sans dépendre exclusivement d'une couleur
de surbrillance.

### 7.4 Performance

-   Charger les ressources à la demande.
-   Compresser les textures et modèles 3D.
-   Utiliser des niveaux de détail si la scène devient complexe.
-   Limiter les lumières dynamiques et les ombres coûteuses.
-   Éviter les allocations répétées dans la boucle de rendu.
-   Décharger les ressources inutilisées.
-   Prévoir une scène de secours et un mode 2D.
-   Mesurer les performances sur plusieurs niveaux de matériel.

------------------------------------------------------------------------

## 8. Modèle de données initial

### User

-   `id` : UUID
-   `email`
-   `password_hash` ou identifiant fournisseur
-   `role` : visitor, curator, admin
-   `created_at`

### Exhibition

-   `id` : UUID
-   `title`
-   `slug` : unique
-   `short_description`
-   `description`
-   `cover_media_id`
-   `status` : draft, published, archived
-   `published_at`
-   `created_by` : FK User
-   `created_at`
-   `updated_at`

### Artwork

-   `id` : UUID
-   `title`
-   `artist_name`
-   `creation_date_text`
-   `description`
-   `medium`
-   `dimensions`
-   `image_media_id`
-   `rights_notice`
-   `alt_text`
-   `created_at`
-   `updated_at`

### ExhibitionArtwork

-   `id` : UUID
-   `exhibition_id` : FK Exhibition
-   `artwork_id` : FK Artwork
-   `room_id` : FK Room
-   `position_x`
-   `position_y`
-   `position_z`
-   `rotation_y`
-   `display_width`
-   `display_height`
-   `sort_order`

### Room

-   `id` : UUID
-   `exhibition_id` : FK Exhibition
-   `name`
-   `scene_config` : JSON
-   `sort_order`

### GuidedTour

-   `id` : UUID
-   `exhibition_id` : FK Exhibition
-   `title`
-   `description`
-   `is_published`

### TourStep

-   `id` : UUID
-   `guided_tour_id` : FK GuidedTour
-   `artwork_id` : FK Artwork
-   `step_order`
-   `mediation_text`
-   `camera_position` : JSON nullable

### MediaAsset

-   `id` : UUID
-   `storage_key`
-   `mime_type`
-   `size_bytes`
-   `width`
-   `height`
-   `created_at`

### Favorite (évolution)

-   `user_id` : FK User
-   `artwork_id` : FK Artwork
-   `created_at`

Les œuvres peuvent être réutilisées dans plusieurs expositions.
`ExhibitionArtwork` porte donc les informations de placement propres à
une exposition.

------------------------------------------------------------------------

## 9. API REST indicative

  ------------------------------------------------------------------------------------------
  Méthode                 Route                                      Rôle
  ----------------------- ------------------------------------------ -----------------------
  GET                     `/api/exhibitions`                         Lister les expositions
                                                                     publiées

  GET                     `/api/exhibitions/{slug}`                  Consulter une
                                                                     exposition

  GET                     `/api/exhibitions/{id}/scene`              Charger la
                                                                     configuration d'une
                                                                     scène

  GET                     `/api/exhibitions/{id}/artworks`           Lister les œuvres d'une
                                                                     exposition

  GET                     `/api/artworks/{id}`                       Consulter une œuvre

  GET                     `/api/exhibitions/{id}/tours`              Lister les parcours

  GET                     `/api/tours/{id}`                          Charger un parcours

  POST                    `/api/admin/exhibitions`                   Créer une exposition

  PATCH                   `/api/admin/exhibitions/{id}`              Modifier une exposition

  POST                    `/api/admin/artworks`                      Créer une œuvre

  PATCH                   `/api/admin/artworks/{id}`                 Modifier une œuvre

  PUT                     `/api/admin/exhibitions/{id}/placements`   Enregistrer les
                                                                     placements

  POST                    `/api/admin/exhibitions/{id}/publish`      Publier une exposition
  ------------------------------------------------------------------------------------------

Les routes d'administration doivent être protégées par rôle et vérifier
les droits sur chaque ressource.

------------------------------------------------------------------------

## 10. Sécurité, droits et contenus

-   Protéger toutes les routes d'administration.
-   Valider les fichiers importés et leurs types MIME.
-   Limiter la taille des images et modèles.
-   Ne pas exposer les clés ou secrets dans le client.
-   Prévenir les injections dans les champs éditoriaux.
-   Afficher les crédits et mentions de droits.
-   N'utiliser que des œuvres et images autorisées pour la
    démonstration.
-   Pour les œuvres sous droits, obtenir les autorisations nécessaires
    ou utiliser des contenus du domaine public et des ressources dont la
    licence est vérifiée.
-   Ne pas supposer qu'une image trouvée sur Internet est libre de
    réutilisation.
-   Prévoir un mécanisme de retrait ou de remplacement d'un contenu
    litigieux.

------------------------------------------------------------------------

## 11. Exigences non fonctionnelles

  -----------------------------------------------------------------------
  Domaine                             Exigence
  ----------------------------------- -----------------------------------
  Performance                         Chargement progressif de la scène
                                      et des textures

  Compatibilité                       Navigateurs desktop modernes,
                                      dégradation propre si WebGL absent

  Accessibilité                       Mode 2D complet, clavier, textes
                                      alternatifs et réduction des
                                      animations

  Responsive                          Contrôles tactiles adaptés ou
                                      bascule vers mode 2D

  Maintenabilité                      Scène, contenu et logique métier
                                      séparés

  Sécurité                            Administration protégée, validation
                                      des données

  Fiabilité                           Une ressource manquante ne doit pas
                                      bloquer toute la visite

  UX                                  Aide de navigation, chargement
                                      visible, possibilité de quitter la
                                      visite
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. Tests et critères d'acceptation

### Tests fonctionnels

-   Le catalogue affiche uniquement les expositions publiées.
-   Une exposition peut afficher ses œuvres dans une liste 2D.
-   Le visiteur peut entrer dans une salle 3D compatible.
-   Les commandes de déplacement sont expliquées et fonctionnelles.
-   Le visiteur ne traverse pas les murs principaux.
-   Une œuvre peut être sélectionnée et sa fiche s'affiche.
-   La fiche peut être fermée sans perdre sa position.
-   Le parcours guidé affiche les étapes dans le bon ordre.
-   Le mode 2D permet d'accéder aux mêmes informations essentielles.
-   Une erreur de texture ne bloque pas la scène.
-   Un utilisateur non autorisé ne peut pas modifier le contenu.

### Tests techniques

-   Tests unitaires des règles de publication et d'association.
-   Tests d'intégration de l'API et des permissions.
-   Tests des transformations de coordonnées.
-   Tests de navigation et de sélection d'œuvres.
-   Tests end-to-end du parcours catalogue → visite → fiche.
-   Vérification manuelle des performances sur plusieurs appareils.
-   Vérification du fonctionnement sans WebGL.

### Définition de terminé

Une fonctionnalité est terminée lorsque son comportement nominal, ses
erreurs principales, ses tests et sa documentation sont présents.

------------------------------------------------------------------------

## 13. Découpage de réalisation

  -----------------------------------------------------------------------
  Lot                     Contenu                 Livrable
  ----------------------- ----------------------- -----------------------
  1\. Cadrage             Public, concept         Cahier des charges
                          d'exposition, parcours  
                          et user stories         

  2\. Direction           Identité du musée,      Maquettes
  artistique              wireframes et design    
                          system                  

  3\. Conception          UML, modèle de données  Dossier technique
                          et architecture de      
                          scène                   

  4\. Socle web           Catalogue et pages      Application web
                          d'exposition            

  5\. Première salle 3D   Géométrie, caméra,      Galerie explorable
                          éclairage et navigation 

  6\. Œuvres interactives Raycasting, fiches et   Visite interactive
                          sélection               

  7\. Parcours guidé      Étapes et textes de     Visite accompagnée
                          médiation               

  8\. Mode 2D             Liste et fiches         Alternative complète
                          accessibles             

  9\. Administration      CRUD des expositions et Back-office
                          œuvres                  

  10\. Qualité            Optimisation, tests et  Version stabilisée
                          accessibilité           

  11\. Livraison          Déploiement,            Musée en ligne
                          documentation et        
                          démonstration           
  -----------------------------------------------------------------------

### Ordre conseillé pour un MVP solo

Construire d'abord une seule salle 3D avec trois à cinq œuvres fictives
ou réutilisables légalement. Valider le déplacement, la sélection et
l'affichage des fiches avant de développer un éditeur de musée complet.
Ajouter ensuite le catalogue, les parcours et le back-office.

------------------------------------------------------------------------

## 14. Livrables attendus pour le portfolio

-   Dépôt Git avec historique de commits lisible.
-   README avec captures et instructions de lancement.
-   Cahier des charges et user stories.
-   Diagramme de cas d'utilisation.
-   Diagramme de classes ou modèle de domaine.
-   Modèle relationnel de données.
-   Maquettes Figma.
-   Schéma de la scène et convention de coordonnées.
-   Documentation des API.
-   Tests automatisés.
-   Application déployée avec une exposition de démonstration.
-   Vidéo courte de visite 3D.
-   Retour d'expérience sur les performances, l'accessibilité et les
    compromis techniques.

### Indicateurs de réussite

-   Le visiteur comprend immédiatement comment commencer la visite.
-   La salle est fluide sur un ordinateur courant ciblé.
-   Les œuvres sont faciles à sélectionner.
-   Les informations restent accessibles en mode 2D.
-   Une exposition peut être modifiée sans changer le code de la scène.
-   Le projet démontre la maîtrise de React, Three.js, des données et de
    la conception d'expérience.

------------------------------------------------------------------------

## 15. Évolutions possibles

-   Plusieurs salles reliées par un plan interactif.
-   Éditeur visuel de placement des œuvres.
-   Visites audio et sous-titres.
-   Parcours scolaires ou thématiques.
-   Mode plein écran et mode cinéma.
-   Support WebXR après validation du produit web.
-   Événements et expositions temporaires.
-   Collaboration entre curateurs.
-   Statistiques anonymisées sur les œuvres consultées.
-   Salles personnalisables à partir de modèles 3D.

------------------------------------------------------------------------

## 16. Risques et décisions à prendre

  -----------------------------------------------------------------------
  Risque                              Réponse proposée
  ----------------------------------- -----------------------------------
  Scène trop lourde                   Salle simple, textures optimisées,
                                      chargement progressif

  Contrôles difficiles                Aide intégrée et alternative 2D

  Incompatibilité WebGL               Détection et bascule vers le mode
                                      2D

  Complexité du back-office           Administration minimale au premier
                                      jalon

  Gestion des droits d'auteur         Utiliser des ressources vérifiées
                                      et afficher les crédits

  Temps de développement 3D           Une salle et un nombre limité
                                      d'œuvres au MVP
  -----------------------------------------------------------------------

**Décisions à valider avant développement :** 1. React Three Fiber ou
Three.js sans couche React. 2. Contrôles première personne ou
déplacement par points. 3. Back-end Next.js ou Spring Boot. 4. Une salle
fixe ou salle configurable dès le MVP. 5. Mode mobile 3D complet ou mode
2D prioritaire sur mobile.

------------------------------------------------------------------------

## 17. Résumé du produit

NEXUS doit être présenté comme un **musée numérique immersif et
administrable**, et non comme une simple démonstration Three.js.

Son intérêt technique repose sur le rendu 3D temps réel, la navigation,
le raycasting, l'optimisation des ressources, la gestion de contenu et
la synchronisation entre scène et données métier. Son intérêt produit
repose sur une expérience culturelle accessible, scénographiée et
consultable depuis un navigateur.
