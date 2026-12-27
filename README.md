# CampusFlow

CampusFlow est une application iOS qui aide les étudiants à organiser leurs cours, suivre leurs échéances et préparer leurs examens. À partir des matières, des tâches en attente et des événements du calendrier, l’application peut générer avec Gemini un plan de révision adapté au temps disponible chaque jour.

**SwiftUI · iOS 18.1+ · Firebase · Gemini · Open-Meteo**

## Fonctionnalités

| Espace | Utilisation |
| --- | --- |
| Accueil | Consulter les indicateurs de progression, la météo locale et les raccourcis vers le calendrier et le plan de révision. |
| Tâches | Créer une tâche, définir sa priorité et son échéance, puis la marquer comme terminée. |
| Cours | Ajouter, modifier et consulter ses matières. |
| Calendrier | Ajouter des événements et retrouver les dates importantes. |
| Concentration | Lancer une session de travail de 25 minutes avec un minuteur. |
| Profil | Choisir le français, l’anglais ou l’arabe, régler le thème et activer les rappels. |

L’interface prend en charge l’écriture de droite à gauche en arabe. Les rappels peuvent être programmés 15 minutes, 1 heure ou 1 jour avant une échéance.

## Démarrage local

Le dépôt s’appelle **CampusFlow**. Le projet Xcode et la cible iOS portent le nom **sana**.

### 1. Ouvrir le projet

Sur un Mac équipé de Git et d’une version de Xcode compatible avec iOS 18.1 ou ultérieur, exécuter les commandes suivantes dans le Terminal.

```bash
git clone git remote add origin https://github.com/sanasou584/CampusFlow-ios.git
cd CampusFlow
open sana.xcodeproj
```

Laisser Swift Package Manager télécharger les dépendances Firebase, Google Sign-In et Google Mobile Ads.

### 2. Configurer Firebase et la connexion Google

Le dépôt contient déjà un fichier `sana/GoogleService-Info.plist`. Pour isoler les données de développement, utiliser un projet Firebase dédié.

1. Dans Xcode, relever le **Bundle Identifier** de la cible `sana`. Sa valeur initiale est `Tekup.sana`.
2. Dans la [console Firebase](https://console.firebase.google.com/), enregistrer une application iOS avec le même identifiant.
3. Dans **Authentication**, activer les fournisseurs **E-mail/Mot de passe** et **Google**.
4. Créer une base **Cloud Firestore**. Configurer les règles pour que chaque utilisateur connecté puisse lire et modifier uniquement son document `users/{uid}` et ses sous-collections `courses`, `tasks` et `events`.
5. Télécharger le fichier `GoogleService-Info.plist` de cette application et remplacer la copie locale dans `sana/`. Vérifier son appartenance à la cible `sana`.
6. Dans `sana/Info.plist`, mettre à jour le schéma d’URL Google sous `CFBundleURLTypes` → `CFBundleURLSchemes` avec la valeur de `REVERSED_CLIENT_ID` du fichier téléchargé.

### 3. Activer le plan de révision avec Gemini (facultatif)

Seule la génération du plan nécessite une clé Gemini. Pour un essai local, créer le fichier **`sana/Secrets.plist`** avec le contenu suivant.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<plist version="1.0">
<dict>
    <key>GEMINI_API_KEY</key>
    <string>VOTRE_CLE_GEMINI</string>
</dict>
</plist>
```

Remplacer la valeur d’exemple et vérifier que Xcode inclut le fichier dans les ressources de la cible. Pour choisir un autre modèle que celui défini dans [GeminiService.swift](sana/Services/GeminiService.swift), ajouter une entrée `GEMINI_MODEL` de type `String` avec un identifiant accessible à votre compte.

> **Confidentialité** — La génération transmet à Gemini des informations sur les cours, les tâches et les événements à venir. Utiliser des données fictives pour les essais. Le fichier `sana/Secrets.plist` est ignoré par Git, mais sa clé reste accessible dans l’application compilée. Pour une distribution publique, effectuer les appels Gemini depuis un serveur qui conserve la clé.

### 4. Lancer l’application

Sélectionner le schéma `sana` et un simulateur sous iOS 18.1 ou ultérieur, puis lancer avec **⌘R**. Sur un appareil physique, sélectionner aussi une équipe de signature dans **Signing & Capabilities**.

## Vérifier le fonctionnement

1. Créer un compte avec une adresse e-mail et un mot de passe.
2. Ajouter une matière « Réseaux » et une tâche « Réviser IPv6 » avec une échéance dans deux jours.
3. Ajouter un examen au calendrier. Fermer puis rouvrir l’application et vérifier que les données réapparaissent.
4. Si Gemini est configuré, ouvrir le plan de révision depuis l’accueil. Choisir 7 jours et 2 heures par jour, puis lancer la génération.
5. Dans les réglages, autoriser les notifications et envoyer une notification de test.

## Repères dans le code

| Fichier | Responsabilité |
| --- | --- |
| [sanaApp.swift](sana/sanaApp.swift) | Initialisation des services, langue et thème |
| [MainViews.swift](sana/Views/MainViews.swift) | Navigation, tableau de bord et tâches |
| [ExtraViews.swift](sana/Views/ExtraViews.swift) | Cours, minuteur, météo et profil |
| [AuthServices.swift](sana/Services/AuthServices.swift) | Inscription, connexion et réinitialisation du mot de passe |
| [StudyStore.swift](sana/Services/StudyStore.swift) | Synchronisation en temps réel avec Firestore |
| [RevisionPlanView.swift](sana/Views/RevisionPlanView.swift) | Choix de la durée et affichage du plan de révision |
| [NotificationService.swift](sana/Services/NotificationService.swift) | Programmation des rappels locaux |
| [WeatherService.swift](sana/Services/WeatherService.swift) | Récupération des prévisions auprès d’Open-Meteo |
