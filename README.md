# UM6P Voix

Application Vue 3 permettant aux étudiants de l'UM6P de consulter les événements du campus et de voter une seule fois par événement. Firebase Authentication gère les comptes et Firestore diffuse les événements et les résultats en temps réel.

## Prérequis Firebase
Lien :https://um6p--events-vote.web.app/
1. Créez un projet dans la [console Firebase](https://console.firebase.google.com/).
2. Activez **Authentication → Sign-in method → E-mail/Mot de passe**.
3. Créez une base **Cloud Firestore** en mode production.
4. Enregistrez une application Web dans les paramètres du projet, puis copiez ses paramètres dans un fichier `.env` à la racine du projet. Utilisez `.env.example` comme modèle. Les variables `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID` et `VITE_FIREBASE_APP_ID` sont nécessaires.
5. Publiez les règles de `firestore.rules` avec la commande de déploiement ci-dessous. Les règles autorisent uniquement les utilisateurs authentifiés dont l'adresse se termine par `@um6p.ma`. Aucune vérification par e-mail n'est requise. Elles lient atomiquement la création d'un vote à l'incrément du compteur correspondant.
6. Dans **Firestore → Data**, créez une collection `events`. Chaque document doit comporter :

   ```text
   img:         string (URL, facultatif)
   title:       string
   description: string
   date:        timestamp
   isFree:      boolean (facultatif)
   Price:       number (facultatif, si payant)
   yesVotes:    number (initialement 0)
   noVotes:     number (initialement 0)
   createdAt:   timestamp (facultatif)
   updatedAt:   timestamp (facultatif)
   ```

L'inscription connecte immédiatement l'étudiant, sans vérification par e-mail ni reconnexion. Les votes sont enregistrés dans `events/{eventId}/votes/{uid}` avec les champs `eventId`, `userId`, `vote` (`yes` ou `no`) et `createdAt`. L’identifiant du document est l’UID de l’étudiant et les règles Firestore rendent ce document immuable, ce qui empêche un second vote.

## Développement local

```sh
npm.cmd install
npm.cmd run dev
```

Sans fichier `.env`, l'application affiche un rappel de configuration au lieu d'échouer au démarrage.

## Déploiement Firebase Hosting et des règles Firestore

Dans PowerShell, utilisez `npm.cmd` et `npx.cmd` pour éviter le blocage de scripts `.ps1` par la stratégie d’exécution. Connectez-vous à Firebase CLI, puis déployez sur le projet associé :

```sh
npx.cmd --yes firebase-tools login
npm.cmd run build
npx.cmd --yes firebase-tools deploy --only hosting,firestore:rules --project um6p--events-vote
```

Les identifiants du SDK Web sont prévus pour être utilisés dans le navigateur ; la sécurité des données repose sur les règles Firestore, et non sur la confidentialité de ces identifiants. Ajoutez le domaine Hosting dans **Authentication → Settings → Authorized domains** si Firebase ne l'a pas ajouté automatiquement.
