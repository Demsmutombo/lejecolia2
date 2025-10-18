# 🍽️ Lejecolia - Restaurant & Centre Événementiel

## 📋 Vue d'Ensemble

**Lejecolia** est un système complet de gestion de restaurant et centre événementiel comprenant :
- 🌐 Site web moderne et responsive
- 📅 Système de réservation en ligne avec chargement dynamique depuis l'API
- 🛍️ Panier d'articles multi-services
- 💰 Calcul automatique des prix
- 📊 Gestion des stocks en temps réel
- 📱 Upload de preuves de paiement Mobile Money

---

## ✅ Configuration Actuelle

**API URL :** `https://mombongo.asdc-rdc.org/api` 🌐  
**Société ID :** `1`  
**Statut :** ✅ Prêt pour les tests

### 📁 Configuration Centralisée Unique
- `api/config.js` → Pages HTML (script classique)
- `api/api-config.js` → Modules ES6 (import/export)
- Les deux pointent vers la **même URL** pour garantir la cohérence
- 📖 Documentation complète: [`api/CONFIG_UNIQUE.md`](api/CONFIG_UNIQUE.md)

---

## 🚀 Démarrage Rapide (3 minutes)

### 1️⃣ Tester l'API

**Test Rapide :**
```
Ouvrir : file:///E:/KANSAS CONSULTING/lejecolia/api/test-api-quick.html
Cliquer : "▶️ Lancer tous les tests"
```

**Test Complet :**
```
Ouvrir : file:///E:/KANSAS CONSULTING/lejecolia/api/test-societe-sites-articles.html
```

### 2️⃣ Tester le Formulaire de Réservation

```
Ouvrir : file:///E:/KANSAS CONSULTING/lejecolia/client/pages/booking.html
```

**Vérifier que :**
- ✅ Les sites se chargent automatiquement depuis l'API en ligne
- ✅ Les services se chargent automatiquement
- ✅ Les prix se calculent automatiquement
- ✅ Le panier fonctionne

### 3️⃣ Tester avec cURL (Optionnel)

```bash
# Tester la société
curl -X 'GET' 'https://mombongo.asdc-rdc.org/api/Societes/1' -H 'accept: application/json'

# Tester les sites
curl -X 'GET' 'https://mombongo.asdc-rdc.org/api/Sites/societe/1' -H 'accept: application/json'

# Tester les articles
curl -X 'GET' 'https://mombongo.asdc-rdc.org/api/Articles/societe/1' -H 'accept: application/json'
```

---

## 📁 Structure du Projet

```
lejecolia/
├── api/                              # 📡 Configuration API
│   ├── config.js                     # ⭐ Configuration principale
│   ├── api-catalogues.js             # Chargement catalogues
│   ├── api-articles.js               # Chargement articles
│   ├── api-resevation.js            # Chargement sites
│   ├── api-prix.js                   # Calcul prix
│   ├── api-reservations.js           # CRUD réservations
│   ├── api-stocks.js                 # Gestion stocks
│   ├── test-api-quick.html          # 🧪 Test rapide
│   └── test-societe-sites-articles.html # 🧪 Test complet
│
├── client/                           # 🌐 Application Web
│   ├── pages/
│   │   ├── booking.html             # ⭐ Formulaire de réservation
│   │   ├── index.html               # Page d'accueil
│   │   ├── menu.html                # Menu
│   │   ├── about.html               # À propos
│   │   ├── service.html             # Services
│   │   ├── team.html                # Équipe
│   │   ├── contact.html             # Contact
│   │   └── testimonial.html         # Témoignages
│   ├── css/                         # Styles
│   ├── js/                          # Scripts
│   └── img/                         # Images
│
└── Documentation/                    # 📚 Documentation
    ├── DEMARRAGE_RAPIDE.md          # 🚀 Guide 3 minutes
    ├── CONFIGURATION_API.md         # 📖 Doc technique
    ├── TEST_FORMULAIRE_RESERVATION.md # 🧪 Guide de test
    └── RESUME_CONFIGURATION.md      # 📋 Résumé
```

---

## 🎯 Fonctionnalités Principales

### 1. **Chargement Dynamique depuis l'API**
- ✅ Sites chargés automatiquement depuis `/api/Sites/societe/1`
- ✅ Catalogues chargés depuis `/api/Catalogues/societe/1`
- ✅ Articles chargés depuis `/api/Articles/societe/1`
- ✅ Stocks chargés depuis `/api/Stocks/article/{id}`

### 2. **Système de Réservation Intelligent**
- ✅ Sélection du site → Articles filtrés pour ce site
- ✅ Sélection d'un article → Prix chargé depuis le stock
- ✅ Modification de la quantité → Validation du stock disponible
- ✅ Panier multi-articles avec calcul total automatique

### 3. **Calcul Automatique des Prix**
```javascript
Prix Total = (Prix Unitaire × Quantité Article) × Nombre de Personnes
```

### 4. **Panier d'Articles Avancé**
- ✅ Ajout/Suppression d'articles
- ✅ Calcul du sous-total
- ✅ Calcul du total final
- ✅ Badge animé avec compteur
- ✅ Modal premium avec résumé complet

### 5. **Upload de Fichiers**
- ✅ Upload de preuve de paiement Mobile Money
- ✅ Capture photo depuis mobile
- ✅ Validation du type et de la taille

---

## 🔗 Endpoints API

| Endpoint | Méthode | Description | URL |
|----------|---------|-------------|-----|
| **Sociétés** | GET | Récupérer une société | `/api/Societes/{id}` |
| **Sites** | GET | Sites d'une société | `/api/Sites/societe/{id}` |
| **Articles** | GET | Articles d'une société | `/api/Articles/societe/{id}` |
| **Catalogues** | GET | Catalogues d'une société | `/api/Catalogues/societe/{id}` |
| **Stocks** | GET | Stock d'un article | `/api/Stocks/article/{id}` |
| **Réservations** | POST | Créer une réservation | `/api/Reservations` |
| **Upload** | POST | Upload fichier | `/api/Upload/image` |

---

## 🧪 Pages de Test

### Test Rapide
**Fichier :** `api/test-api-quick.html`

**Fonctionnalités :**
- ✅ Tester tous les endpoints en un clic
- ✅ Afficher les commandes curl équivalentes
- ✅ Voir les réponses JSON formatées

### Test Complet
**Fichier :** `api/test-societe-sites-articles.html`

**Fonctionnalités :**
- ✅ Interface visuelle moderne
- ✅ Cartes pour les sites
- ✅ Liste des articles avec prix
- ✅ Statistiques en temps réel
- ✅ Bouton de rechargement

---

## 📚 Documentation

### Guides Rapides
| Document | Temps | Description |
|----------|-------|-------------|
| 🚀 [DEMARRAGE_RAPIDE.md](DEMARRAGE_RAPIDE.md) | 3 min | Commencer rapidement |
| 📋 [RESUME_CONFIGURATION.md](RESUME_CONFIGURATION.md) | 5 min | Résumé complet |

### Documentation Technique
| Document | Temps | Description |
|----------|-------|-------------|
| 📖 [CONFIGURATION_API.md](CONFIGURATION_API.md) | 10 min | Configuration API détaillée |
| 🧪 [TEST_FORMULAIRE_RESERVATION.md](TEST_FORMULAIRE_RESERVATION.md) | 5 min | Guide de test booking.html |
| 🧪 [TEST_FORMULAIRE_INDEX.md](TEST_FORMULAIRE_INDEX.md) | 3 min | Guide de test index.html |
| 📚 [api/README-COMPLET.md](api/README-COMPLET.md) | 15 min | Documentation complète |

---

## 🔧 Configuration

### Modifier l'URL de l'API

**⚠️ IMPORTANT**: Modifier dans **les DEUX fichiers** pour maintenir la cohérence

#### Fichier 1: `api/config.js` (pour pages HTML)

```javascript
const API_CONFIG = {
    BASE_URL: 'https://mombongo.asdc-rdc.org/api',  // 🔧 Changer ici
    SOCIETE_ID: 1  // 🔧 ID de votre société
};
```

#### Fichier 2: `api/api-config.js` (pour modules ES6)

```javascript
const API_BASE_URL = 'https://mombongo.asdc-rdc.org/api';  // 🔧 Changer ici
const SOCIETE_ID = 1;  // 🔧 ID de votre société
```

📖 **Documentation complète**: Voir [`api/CONFIG_UNIQUE.md`](api/CONFIG_UNIQUE.md)

---

## 🐛 Dépannage

### Problème : Les sites ne se chargent pas

**Console (F12) :**
```
❌ Erreur lors du chargement des sites
```

**Solutions :**
1. Vérifier que l'API en ligne est accessible
2. Tester l'URL : `https://mombongo.asdc-rdc.org/api/Sites/societe/1`
3. Vérifier la connexion internet
4. Vérifier que les deux fichiers de configuration pointent vers la même URL
5. Voir la console pour les erreurs CORS

### Problème : Erreur CORS

**Message :**
```
Access to fetch blocked by CORS policy
```

**Solution :** Configurer CORS sur le serveur API :
```csharp
app.UseCors(policy => policy
    .AllowAnyOrigin()
    .AllowAnyMethod()
    .AllowAnyHeader());
```

### Problème : URL de Configuration Incorrecte

**Symptôme :** Les données ne se chargent pas ou erreurs 404

**Solution :**
1. Vérifier que `api/config.js` et `api/api-config.js` ont la **même URL**
2. URL actuelle : `https://mombongo.asdc-rdc.org/api`
3. Recharger la page (Ctrl + F5)
4. Vérifier dans la console : `console.log(API_CONFIG.BASE_URL)`

---

## 📊 Flux de Travail

```
┌─────────────────────────────────────────────┐
│  1. Utilisateur ouvre booking.html          │
│     ↓                                        │
│  2. Scripts API se chargent                 │
│     ↓                                        │
│  3. Sites et Catalogues se chargent         │
│     ↓                                        │
│  4. Utilisateur sélectionne un site         │
│     ↓                                        │
│  5. Articles du site se chargent            │
│     ↓                                        │
│  6. Utilisateur sélectionne un article      │
│     ↓                                        │
│  7. Prix se charge depuis le stock          │
│     ↓                                        │
│  8. Utilisateur modifie la quantité         │
│     ↓                                        │
│  9. Prix se recalcule automatiquement       │
│     ↓                                        │
│  10. Utilisateur ajoute au panier           │
│     ↓                                        │
│  11. Badge panier mis à jour                │
│     ↓                                        │
│  12. Utilisateur confirme la réservation    │
│     ↓                                        │
│  13. Réservation envoyée à l'API            │
│     ↓                                        │
│  14. Notification de succès                 │
└─────────────────────────────────────────────┘
```

---

## ✅ Checklist de Validation

### Configuration
- [x] URL API configurée
- [x] Scripts API ajoutés au formulaire
- [x] Endpoints testés

### Tests API
- [ ] Test société réussi
- [ ] Test sites réussi
- [ ] Test articles réussi
- [ ] Test catalogues réussi

### Tests Formulaire
- [ ] Sites se chargent
- [ ] Catalogues se chargent
- [ ] Articles se filtrent par site
- [ ] Prix se calculent
- [ ] Panier fonctionne
- [ ] Soumission fonctionne

---

## 🚀 Prochaines Étapes

### Maintenant
1. ✅ Ouvrir `api/test-api-quick.html`
2. ✅ Tester tous les endpoints
3. ✅ Ouvrir `client/index.html` - Tester le formulaire de la page d'accueil
4. ✅ Ouvrir `client/pages/booking.html` - Tester le formulaire complet
5. ✅ Vérifier que les deux formulaires chargent les mêmes données de l'API

### Ensuite
1. 📊 Remplir la BDD avec les vraies données
2. 🧪 Tester avec des données réelles
3. 📱 Tester sur mobile
4. 🌐 Tester sur le réseau local

### Production
1. 🔒 Configurer un certificat SSL valide
2. ⚙️ Configurer CORS correctement
3. 🚀 Déployer sur un serveur
4. 📊 Activer le monitoring

---

## 💡 Conseils

### Développement
- ✅ Toujours ouvrir la console (F12) pour déboguer
- ✅ Utiliser les pages de test pour vérifier les endpoints
- ✅ Modifier uniquement `api/config.js` pour changer l'URL
- ✅ Regarder l'onglet Network pour voir les requêtes

### Production
- ✅ Utiliser HTTPS avec un certificat valide
- ✅ Configurer CORS correctement
- ✅ Activer la compression gzip
- ✅ Mettre en cache les ressources statiques

---

## 📞 Support

### Documentation
- 📖 [DEMARRAGE_RAPIDE.md](DEMARRAGE_RAPIDE.md) - Commencer rapidement
- 📖 [CONFIGURATION_API.md](CONFIGURATION_API.md) - Configuration détaillée
- 📖 [TEST_FORMULAIRE_RESERVATION.md](TEST_FORMULAIRE_RESERVATION.md) - Guide de test

### Pages de Test
- 🧪 `api/test-api-quick.html` - Test rapide
- 🧪 `api/test-societe-sites-articles.html` - Test complet

### Débogage
- F12 → Console : Voir les logs
- F12 → Network : Voir les requêtes API
- F12 → Application : Voir le storage

---

## 🎉 Résumé

✅ **Projet Lejecolia** - Restaurant & Centre Événementiel  
✅ **Configuration API Unique** - `https://mombongo.asdc-rdc.org/api` 🌐  
✅ **Formulaire Dynamique** - Chargement automatique depuis l'API en ligne  
✅ **Configuration Centralisée** - 2 fichiers synchronisés (HTML & ES6)  
✅ **Pages de Test** - 2 pages pour tester les endpoints  
✅ **Documentation Complète** - 5 guides détaillés  
✅ **Prêt à l'emploi** - Système opérationnel en ligne !

---

**🚀 Commencez par :** [DEMARRAGE_RAPIDE.md](DEMARRAGE_RAPIDE.md)

---

**Date :** 17 octobre 2025  
**Version :** 1.0  
**Statut :** ✅ Opérationnel  
**Auteur :** Kansas Consulting

#   l e j e c o l i a 2  
 