# BK Service - Gestion des Camions et Statistiques

Système complet de gestion des véhicules (camions) avec authentification, enregistrement et rapports quotidiens pour BK Service.

## 🚀 Fonctionnalités

### 🔐 Authentification (djo.html)
- Page d'accueil avec question "Avez-vous un compte?"
- Connexion pour utilisateurs existants
- Inscription pour nouveaux utilisateurs
- Sauvegarde sécurisée en localStorage
- Utilisateur de démonstration : `jean@example.com` / `demo123`

### 📋 Enregistrement des Camions (accueil.html)
- Formulaire complet pour enregistrer les véhicules avec :
  - Numéro de plaque
  - Type de marchandise
  - Provenance et Destination
  - Numéro d'Exonération (E)
  - Nom du déclarant et exportateur
  - Numéro de téléphone
  - Montant payé à la DGI
  - Type de camion (10 roues, 6 roues, bâché, citerne, frigorifique, autre)
  - **Marque du véhicule** (Mercedes-Benz, Volvo, Scania, Carter, Iveco, MAN, Hino, autre)
  - Observations optionnelles

### 📊 Gestion Globale des Enregistrements (enregistrement.html)
- Affichage de tous les enregistrements avec filtres
- Filtre par mois et année
- Statistiques en temps réel :
  - Total des camions
  - Montant total DGI
  - Type de camion dominant
  - Marchandise la plus fréquente
- Export des données en CSV
- Impression du tableau
- Suppression d'enregistrements

### 📈 Rapport Quotidien (rapport.html)
- Compte rendu complet de la journée
- Statistiques du jour :
  - Total véhicules enregistrés
  - Montant total et moyen par véhicule
  - Type et marque dominants
  - Marchandise la plus fréquente
- Sélecteur de date pour voir d'autres jours
- Tableau détaillé avec horaires
- Export en CSV du rapport quotidien
- Impression du rapport

## 📁 Structure des Fichiers

```
d:/DJO PL'K/
├── djo.html                 # Page d'authentification
├── accueil.html             # Enregistrement des camions
├── enregistrement.html       # Gestion globale des enregistrements
├── rapport.html             # Rapport quotidien
├── djo.css                  # Styles (design moderne et responsive)
├── djo.js                   # Logique JavaScript centralisée
└── README.md                # Ce fichier
```

## 🎨 Design

- Interface moderne avec dégradé pourpluie/bleu
- Gravure "BK SERVICE" en arrière-plan
- Design responsive (mobile, tablette, desktop)
- Animations fluides
- Notifications élégantes
- Mode impression optimisé

## 💾 Stockage des Données

Toutes les données sont stockées localement en **localStorage** :
- `bkServiceUsers` : Liste des utilisateurs
- `currentUser` : Utilisateur actuellement connecté
- `bkServiceRecords` : Tous les enregistrements de camions

Les données persistent même après fermeture du navigateur.

## 🔄 Flux Utilisateur Complet

1. **Authentification** (djo.html)
   - "Avez-vous un compte?" → Oui/Non
   - Connexion ou Inscription

2. **Accueil** (accueil.html)
   - Remplissage du formulaire de camion
   - Enregistrement automatique
   - Redirection vers enregistrement.html

3. **Gestion** (enregistrement.html)
   - Vue d'ensemble de tous les enregistrements
   - Filtres par mois/année
   - Export et statistiques

4. **Rapport** (rapport.html)
   - Compte rendu quotidien
   - Sélection de dates
   - Statistiques détaillées
   - Export du rapport

## ⚙️ Installation & Utilisation

### Prérequis
- Un navigateur web moderne (Chrome, Firefox, Safari, Edge)
- Aucune installation requise !

### Démarrage
1. Ouvrez `djo.html` dans votre navigateur
2. Choisissez "Oui, je me connecte" ou "Non, je m'inscris"
3. Utilisez les données de démo si c'est votre première visite
4. Commencez à enregistrer vos camions !

## 📊 Données de Démonstration

Utilisateur par défaut :
- **Email** : jean@example.com
- **Mot de passe** : demo123

## 📱 Caractéristiques Techniques

### Frontend
- HTML5 semantic + CSS3 modern
- JavaScript vanilla (ES6+)
- LocalStorage API
- Responsive design avec media queries
- Print CSS optimisé

### Fonctionnalités Avancées
- Validation de formulaire complète
- Gestion des erreurs et notifications
- Export CSV automatisé
- Filtrage et recherche dynamique
- Statistiques en temps réel
- Mode impression dédié

## 🔒 Sécurité

- Validation des données en front-end
- Gestion des erreurs robuste
- Les mots de passe sont stockés localement (considérer le chiffrement pour production)

## 📈 À Améliorer (Version Future)

- [ ] Backend avec base de données (MongoDB/PostgreSQL)
- [ ] Authentification sécurisée (JWT)
- [ ] Chiffrement des données
- [ ] Synchronisation cloud
- [ ] API REST
- [ ] Dashboard administrateur
- [ ] Support multi-langues
- [ ] Notifications par email

## 📄 Licence

Libre d'utilisation pour BK Service.

## 👤 Auteur

Développé pour BK Service - Gestion des transports routiers

---

**Version** : 1.0
**Dernière mise à jour** : 13 avril 2026
