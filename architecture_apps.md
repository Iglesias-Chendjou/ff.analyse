# Architecture multi-apps FoodFirst

> Cette architecture sert **7 rôles utilisateurs** avec **4 applications** seulement, en regroupant les rôles qui partagent la même UX/device plutôt qu'en créant une app par rôle.

## Vue d'ensemble

```
┌────────────────────────────────────────────────────────────────┐
│                        ff.api (ASP.NET)                         │
│              Backend unique — point central d'auth              │
│           Tous les rôles utilisent les mêmes endpoints          │
└────────────┬─────────────┬─────────────┬─────────────┬─────────┘
             │             │             │             │
        ┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐
        │ ff.front │  │ff.mobile │  │ ff.admin │  │ ff.field │
        │ (web)    │  │(Flutter) │  │ (Angular)│  │(Angular  │
        │          │  │          │  │          │  │ PWA)     │
        └──────────┘  └──────────┘  └──────────┘  └──────────┘
            │              │              │              │
        Client web    Client mobile   Admin desktop   Terrain mobile
                                      + magasin       (Collecteur /
                                      tablette        Préparateur /
                                      + portail B2B   Livreur)
```

## Mapping rôle → app → device

| Rôle | App | Device | Justification |
|---|---|---|---|
| **Client** (web) | `ff.front` | Desktop / mobile web | Surf long, recherche, panier, checkout |
| **Client** (mobile) | `ff.mobile` | iOS / Android | Usage rapide pouce, notifs push |
| **Admin** | `ff.admin` | Desktop | KPIs, dashboards, tableaux |
| **StoreManager** (magasin) | `ff.admin` (module `store-backoffice`) | Tablette en magasin | Device fixe, cochage stock, gros boutons |
| **Supplier** (fournisseur B2B) | `ff.admin` (module `supplier-portal`) | Desktop | Soumission d'offres, suivi B2B |
| **Collector** | `ff.field` | Mobile perso (PWA) | Terrain, scan, GPS, offline |
| **Preparer** | `ff.field` | Mobile perso ou tablette entrepôt | Picking liste par liste, scan |
| **Delivery** (livreur) | `ff.field` | Mobile perso (PWA) | Terrain, scan, GPS, photo, signature |

## Les 4 apps

### `ff.front` — Site web client
- **Stack** : Angular 21, NgRx, Stripe Elements, SignalR client, FCM web
- **Rôles** : Client
- **Statut** : ✅ existant

### `ff.mobile` — App mobile client
- **Stack** : Flutter (Dart), Riverpod/BLoC, Dio, Stripe SDK, FCM, SignalR
- **Rôles** : Client
- **Statut** : ✅ existant

### `ff.admin` — Back-office + admin desktop + portail B2B + tablette magasin
- **Stack** : Angular 21, NgRx, Angular Material, Leaflet, SignalR, FCM
- **Rôles** : Admin, StoreManager, Supplier
- **Modules internes** : `dashboard/`, `orders/`, `stores/`, `catalog/`, `zones/`, `users/`, `deliveries/`, `subscriptions/`, `surprise-box/`, `suppliers/`, `traceability/`, `notifications/`, `store-backoffice/`, `supplier-portal/`
- **Statut** : ✅ existant (le module `delivery-pwa/` historiquement prévu est désormais déplacé dans `ff.field`)

### `ff.field` — PWA terrain unifiée
- **Stack** : Angular 21 standalone + signals, @angular/service-worker, @zxing/ngx-scanner, dexie (IndexedDB), leaflet, SignalR, FCM web push
- **Rôles** : Collector, Preparer, Delivery
- **Routing** : login unique → JWT contient `role` → redirection automatique vers `/collector`, `/preparer` ou `/courier`
- **Particularités** : PWA installable sur smartphone perso, offline-first via OfflineQueue (Dexie), cache assets via ServiceWorker
- **Statut** : 🆕 scaffold créé

## Pourquoi 4 apps et pas 7

### Le coût caché des apps multiples
- 7 codebases → 7 pipelines CI/CD, 7 stores, 7 sets de configs
- DTOs et modèles dupliqués 7 fois (ou maintenus dans une lib partagée lourde)
- Mise à jour d'un endpoint API → 7 PR à propager
- Auth/JWT/SignalR/FCM : 7 implémentations à maintenir synchronisées
- À 2 cofondateurs, c'est intenable

### Le bon critère de découpage : pas le rôle, mais l'UX/device
Les rôles **Collector**, **Preparer**, **Delivery** partagent ~80 % des écrans (liste de tâches, scan code-barres, photo, GPS, validation statut, signature, offline). Les 20 % restants sont gérés par routing/guards **dans la même app**, pas par des apps séparées.

À l'inverse, le **magasin** (tablette fixe, secteur, cochage stock) a une UX si différente du terrain mobile qu'il reste dans `ff.admin`.

## Modèle d'auth

### `ff.front` et `ff.mobile`
Login client classique (email + password). Endpoint `POST /api/auth/login`.

### `ff.admin`
- Login admin (email + password)
- Login magasin (storeId + PIN) via `POST /api/auth/store-login`
- Login fournisseur (espace dédié dans le portail)

### `ff.field`
Login unique → JWT renvoie `role` (`Collector | Preparer | Delivery`) → redirection automatique.

```
POST /api/auth/login → JWT { sub, email, role: "Collector" }

ff.field:
├── role === "Collector" → /collector
├── role === "Preparer"  → /preparer
└── role === "Delivery"  → /courier
```

Le `RoleGuard` interdit l'accès croisé entre rôles.

## Communications

Toutes les apps communiquent **uniquement avec `ff.api`** (REST + SignalR). Pas de communication directe entre apps.

```
ff.front     ─┐
ff.mobile    ─┼──→  ff.api  ──→  SQL Server
ff.admin     ─┤        │
ff.field     ─┘        ├──→ Stripe
                       ├──→ Firebase Cloud Messaging
                       └──→ OpenFoodFacts
```

SignalR pousse le temps réel :
- Position GPS du livreur (`DeliveryTrackingHub`) → `ff.front`, `ff.mobile`, `ff.admin`
- Nouvelles tournées assignées → `ff.field`
- Statut de commande → `ff.front`, `ff.mobile`, `ff.admin`

## Endpoints par app (recouvrement attendu)

| Endpoint | front | mobile | admin | field |
|---|:---:|:---:|:---:|:---:|
| `POST /api/auth/login` | ✅ | ✅ | ✅ | ✅ |
| `POST /api/auth/store-login` | | | ✅ | |
| `GET /api/products/available` | ✅ | ✅ | | |
| `POST /api/orders` | ✅ | ✅ | | |
| `GET /api/orders` (admin tous) | | | ✅ | |
| `POST /api/stores/{id}/inventory/publish` | | | ✅ | |
| `GET /api/runs/mine` (collecteur) | | | | ✅ |
| `POST /api/store-pickups/{id}/scan` | | | | ✅ |
| `GET /api/preparations/queue` | | | | ✅ |
| `GET /api/deliveries/mine` (livreur) | | | | ✅ |
| `PUT /api/deliveries/{id}/location` | | | | ✅ |

## Cohérence avec le modèle de données

L'extension à 3 rôles terrain a entraîné 3 changements côté API (déjà appliqués) :

1. **`UserRole` étendu** : ajout de `Collector` et `Preparer`
2. **Nouvelles entités de collecte** : `CollectionRun` (tournée de ramassage d'un collecteur sur N magasins), `StorePickup` (passage chez un magasin), `StorePickupItem` (article collecté)
3. **`Order` enrichi** pour le rôle Preparer : `PreparedByUserId`, `PreparationStartedAt` (`PreparedAt` existait déjà pour la fin)

Migration EF à générer : `AddCollectionRuns`.

## Évolution future

Si une 8ᵉ ou 9ᵉ catégorie d'utilisateur apparaît (ex. **inspecteur AFSCA** externe avec accès lecture seule, ou **partenaire associatif** pour récupérer les invendus), elles s'intègrent dans `ff.admin` ou `ff.field` selon le device et l'usage — pas dans une nouvelle app.

## Coût opérationnel

| Avec 7 apps | Avec 4 apps |
|---|---|
| 7 dépôts Git | 4 dépôts |
| 7 pipelines CI/CD | 4 pipelines |
| ~7 × 300 Mo node_modules | ~3 × 300 Mo + Flutter |
| Auth/SignalR/FCM ×7 | ×4 |
| Onboarding dev : 7 archis | 4 archis |

→ **Économie estimée : 40-50 % du temps DevOps**, à 2 cofondateurs c'est non négligeable.
