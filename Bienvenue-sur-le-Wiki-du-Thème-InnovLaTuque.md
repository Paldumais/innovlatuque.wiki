**## Installation et Configuration**
Cette page vous guide à travers les étapes nécessaires pour installer et configurer correctement le thème sur un site WordPress.

**## Prérequis**
Un site WordPress fonctionnel (version 5.8 ou supérieure).
PHP version 7.4 ou supérieure.

**## Étapes d'Installation**
Télécharger le Thème : Récupérez la dernière version du thème depuis le dépôt GitHub et compressez le dossier innovlatuquetheme en un fichier .zip.

Téléverser sur WordPress :

Dans votre tableau de bord WordPress, naviguez vers Apparence > Thèmes.

Cliquez sur Ajouter, puis sur Téléverser un thème.

Choisissez votre fichier innovlatuquetheme.zip et cliquez sur Installer maintenant.

Activer le Thème : Une fois l'installation terminée, cliquez sur Activer.

Configuration Initiale (Essentiel)
Pour que le thème fonctionne correctement, vous devez suivre ces trois étapes de configuration.

**## 1. Configurer la Page d'Accueil**
Le thème utilise une page d'accueil statique.

Créez une nouvelle page en allant dans Pages > Ajouter. Donnez-lui un titre, par exemple, "Accueil".

Allez dans Réglages > Lecture.

Dans la section "La page d'accueil affiche", sélectionnez "Une page statique".

Dans le menu déroulant "Page d'accueil", choisissez la page "Accueil" que vous venez de créer.

Enregistrez les modifications.

**## 2. Configurer la Clé API Gemini**
Les fonctionnalités d'IA nécessitent une clé API Google Gemini.

Allez dans Apparence > Personnaliser.

Ouvrez la section "Paramètres InnovLaTuque".

Entrez votre clé API dans le champ Clé API Gemini. La clé est stockée de manière sécurisée et n'est jamais exposée publiquement.

Cliquez sur Publier pour sauvegarder.

**## 3. Configurer le Menu de Navigation**
Allez dans Apparence > Menus.

Créez un nouveau menu.

Ajoutez des éléments de menu en utilisant des "Liens personnalisés" pour les sections de la page d'accueil. Utilisez les ancres suivantes comme URL :

#features (pour "À la une")

#directory (pour la "Carte de l'Innovation")

#idea-generator (pour le "Générateur d'idées")

#adventure-planner (pour le "Planificateur d'Aventure")

Pour le bouton "Proposer un projet", ajoutez un lien personnalisé avec # comme URL. Ensuite, activez les "Classes CSS" dans les "Options de l'écran" (en haut à droite) et ajoutez la classe js-open-modal à cet élément de menu.

Dans la section "Réglages du menu", cochez la case "Menu Principal" pour assigner votre menu à l'emplacement prévu par le thème.

Enregistrez le menu.

**Gestion du Contenu**
Cette section explique comment gérer le contenu dynamique de votre site depuis l'administration WordPress.

Gérer le Répertoire d'Organisations
Le répertoire affiché sur la carte interactive est géré via un type de contenu personnalisé "Organisation".

Ajouter une Organisation :

Dans le menu principal de WordPress, allez dans Organisations > Ajouter.

Titre : Entrez le nom de l'entreprise ou du projet.

Contenu : Rédigez une courte description qui apparaîtra dans la popup de la carte.

Secteur : Dans la barre latérale droite, assignez un ou plusieurs secteurs (Forêt, Tech, Tourisme, etc.). Vous pouvez en créer de nouveaux si nécessaire.

Coordonnées : En bas de la page, dans la boîte "Coordonnées de l'Organisation", entrez la latitude et la longitude précises. Un outil comme [latlong.net](https://www.latlong.net/) peut vous aider à les trouver.

Publier : Une fois publié, le nouveau point apparaîtra automatiquement sur la carte.

**Gérer le Pied de Page**
Le pied de page est entièrement modulaire.

Allez dans Apparence > Widgets.

Vous y trouverez quatre zones : Pied de page - Colonne 1 à 4.

Utilisez des blocs "Titre", "Liste", "Paragraphe" ou "HTML personnalisé" pour construire le contenu de chaque colonne.

**Fonctionnalités Clés**
Ce thème intègre plusieurs fonctionnalités avancées pour une expérience utilisateur unique.

Mode Sombre : Un interrupteur dans le pied de page permet aux utilisateurs de basculer entre un thème clair et un thème sombre. Leur préférence est sauvegardée dans leur navigateur.

Animation d'Aurores Boréales : La bannière principale affiche une animation générée en temps réel qui réagit subtilement aux mouvements de la souris, créant une ambiance immersive.

Système Bilingue : Le site gère le français et l'anglais via un fichier de traduction translations.json. Le choix de la langue est également sauvegardé.

**Outils d'IA (Gemini)** :

Générateur d'idées : Propose des concepts de projets basés sur des mots-clés.

Planificateur d'aventure : Crée des itinéraires touristiques locaux.

Assistant de projet : Aide à améliorer des descriptions et à suggérer des noms de startups.

**Développement et Contribution**
Cette section est destinée aux développeurs qui souhaitent contribuer au projet.

**Standards de Codage**
Le thème s'efforce de respecter les WordPress Coding Standards pour le PHP et des pratiques modernes pour le JavaScript (structure modulaire, ES6+).

**Structure des Fichiers**
/inc/ : Contient la logique PHP modulaire (Customizer, CPT, API, etc.).

/assets/ : Contient les fichiers statiques (CSS, JS, JSON).

/template-parts/ : Contient les sections modulaires de la page d'accueil pour un code plus propre.

**Processus de Build (Optimisation)**
Pour la production, il est recommandé de ne pas utiliser le CDN de Tailwind CSS. Un processus de build avec Node.js/npm et Tailwind CLI devrait être utilisé pour :

Scanner tous les fichiers .php et .js du thème.

Générer un fichier style.css minifié contenant uniquement les classes CSS utilisées.

Remplacer l'appel au CDN dans functions.php par un appel à ce fichier local.