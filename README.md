
# 💍 WEDDINGPLANNER

WEDDINGPLANNER est une application mobile francophone dédiée à la mise en relation des futur(e)s marié(e)s avec un réseau de prestataires qualifiés.
Elle centralise tous les services indispensables pour organiser un mariage parfait : lieux, décorateurs, photographes, traiteurs, DJ, voyages de noces…
Son objectif est de simplifier la planification d’un mariage en un seul endroit, avec un design élégant et une navigation intuitive.

## 🎯 Concept
Organiser un mariage est souvent un défi : il faut trouver les bons prestataires, gérer le budget, suivre les préparatifs, tout en évitant le stress.
**WEDDINGPLANNER** apporte une solution digitale complète pour :
- **Trouver rapidement des prestataires** selon leur spécialité, emplacement et prix.
- **Comparer** plusieurs offres en un coup d’œil.
- **Gérer son budget** directement depuis l’application.
- **S’inspirer** grâce à des galeries de photos et des citations motivantes.
- **Planifier** sa lune de miel en quelques clics.

## 📱 Fonctionnalités principales
- **Accueil avec barre de recherche**
- **Liste de prestataires**
- **Onglets thématiques**
- **Connexion et inscription Firebase (Email + Google optionnel)**
- **Gestion et suivi du budget**
- **Citations inspirantes**
- **Interface moderne et intuitive**

## 🛠️ Stack technique
- Flutter (iOS & Android)
- Firebase Authentication + Firestore
- Firebase Storage
- GitHub Actions (build APK/AAB)

## 🚀 Installation rapide
1. Cloner le projet
   ```bash
   git clone <YOUR_REPO_URL>
   cd WEDDINGPLANNER_ready_to_code
   ```
2. Installer les dépendances
   ```bash
   flutter pub get
   ```
3. Configurer Firebase
   - Crée un projet Firebase
   - Télécharge `google-services.json` (Android) et `GoogleService-Info.plist` (iOS)
   - Place `google-services.json` dans `android/app/`
   - Place `GoogleService-Info.plist` dans `ios/Runner/`
4. Lancer l’application
   ```bash
   flutter run
   ```

Voir `README_CI.md` pour la configuration CI (GitHub Actions) et la génération automatique d'APK.
