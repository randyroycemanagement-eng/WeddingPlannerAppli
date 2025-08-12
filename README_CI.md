# 📦 CI/CD avec GitHub Actions

Ce projet inclut un workflow GitHub Actions pour construire un APK Android automatiquement.

## Étapes
1. Pousser ce projet sur un repo GitHub
2. Aller dans l’onglet **Actions** et activer GitHub Actions
3. Lancer le workflow `Android CI - Build APK`
4. Télécharger l'APK depuis les **Artifacts**

Pour un APK Release signé :
- Ajouter les secrets `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_PASSWORD`, `ANDROID_KEY_ALIAS`
- Fournir également `google-services.json`
