
# CI/CD - GitHub Actions (WEDDINGPLANNER)

Ce dépôt inclut un workflow GitHub Actions pour builder automatiquement un APK Android (debug ou release).

## Utilisation rapide
1. Pousser ce dépôt sur GitHub (branche main).
2. Dans l'onglet Actions, lancer le workflow **Android CI - Build APK** (Run workflow).
3. Sélectionner `build_type`: `debug` ou `release`.

## Secrets recommandés pour release
- ANDROID_KEYSTORE_BASE64 : contenu base64 du keystore (.jks)
- ANDROID_KEYSTORE_PASSWORD
- ANDROID_KEY_PASSWORD
- ANDROID_KEY_ALIAS

## Optionnel: google-services.json via secret
Pour garder `google-services.json` hors du repo, encode-le en base64 et ajoute-le en secret `FIREBASE_CONFIG_ANDROID_BASE64`. Le workflow peut être modifié pour écrire ce fichier avant la build.
