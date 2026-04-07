# 📐 Diagrammes UML — Plateforme Anti-Gaspi Bruxelles

## Stack technique
- **Frontend** : Angular 21 (app web client style TGTG + back-office magasin + dashboard livreur + admin)
- **Backend** : ASP.NET (C# / Entity Framework Core)
- **Mobile** : Flutter (iOS + Android)
- **BDD** : SQL Server
- **Paiement** : Stripe (CB + Bancontact + Billing pour abonnements)
- **Push** : Firebase Cloud Messaging
- **Temps réel** : SignalR (ASP.NET) pour le suivi de livraison

---

## Fichiers

| # | Fichier | Diagramme | Description |
|---|---------|-----------|-------------|
| 1 | `01_use_case.puml` | **Cas d'utilisation** | 5 acteurs (Client, Magasin, Livreur, Admin, Stripe), ~35 use cases répartis en 4 espaces |
| 2 | `02_class_diagram.puml` | **Classes / Modèle de données** | 15 entités SQL Server : User, Store, ProductTemplate, StoreInventory, Order, OrderItem, Payment, Delivery, DeliveryPerson, Zone, Subscription, Notification, TraceabilityLog, Address, ProductCategory |
| 3 | `03_sequence_diagrams.puml` | **Séquences (x3)** | SEQ_01: Flux commande complet (panier→paiement→préparation→livraison), SEQ_02: Cochage magasin, SEQ_03: Abonnement récurrent Stripe Billing |
| 4 | `04_activity_diagrams.puml` | **Activités (x2)** | ACT_01: Workflow opérationnel quotidien complet (5 swimlanes), ACT_02: Cycle de vie abonnement |

---

## Comment visualiser

### Option 1 : Extension VS Code
Installer l'extension **PlantUML** (jebbs.plantuml) dans VS Code.
- `Alt+D` pour prévisualiser
- `Ctrl+Shift+P` → "PlantUML: Export Current Diagram" pour exporter en PNG/SVG

### Option 2 : IntelliJ / Rider
Installer le plugin **PlantUML integration**.
Les fichiers `.puml` se prévisualisent directement dans l'IDE.

### Option 3 : En ligne
Copier le contenu dans [plantuml.com/plantuml](https://www.plantuml.com/plantuml/uml/) pour un rendu immédiat.

### Option 4 : CLI
```bash
# Installer PlantUML
sudo apt install plantuml

# Générer tous les PNG
plantuml *.puml -tpng

# Ou en SVG (meilleure qualité)
plantuml *.puml -tsvg
```

---

## Correspondance avec la base SQL Server

Le diagramme de classes (`02_class_diagram.puml`) se traduit directement en tables SQL Server via Entity Framework Core :

```
User              → dbo.Users
Address           → dbo.Addresses
Store             → dbo.Stores
Zone              → dbo.Zones
ProductCategory   → dbo.ProductCategories
ProductTemplate   → dbo.ProductTemplates
StoreInventory    → dbo.StoreInventories
Order             → dbo.Orders
OrderItem         → dbo.OrderItems
Payment           → dbo.Payments
Delivery          → dbo.Deliveries
DeliveryPerson    → dbo.DeliveryPersons
Subscription      → dbo.Subscriptions
Notification      → dbo.Notifications
TraceabilityLog   → dbo.TraceabilityLogs
```

---

## Horaires opérationnels clés

| Heure | Activité |
|-------|----------|
| 08h - 18h | Clients passent commande sur l'app |
| Avant 18h | Magasins cochent les produits disponibles |
| 18h - 22h | Collecte dans les magasins partenaires |
| 22h - 05h | Tri, emballage, préparation en chambre froide |
| 06h - 11h | Livraisons par zone |
| 11h - 12h | Bilan journalier + don des invendus aux associations |
