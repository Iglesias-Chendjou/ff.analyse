# 📐 Diagrammes UML — Plateforme Anti-Gaspi Bruxelles

## Modèle économique

FoodFirst est une plateforme anti-gaspi à Bruxelles fondée sur **trois sources d'approvisionnement coexistantes**, dont **le focus principal est désormais la revalorisation des produits invendables en magasin** :

1. **Source n°1 (focus) — Invendables des magasins partenaires** : produits parfaitement consommables que les magasins (Delhaize, Colruyt, Carrefour, etc.) ne peuvent plus écouler en circuit normal pour des raisons logistiques ou cosmétiques. Sous-types :
   - `DamagedPackaging` — emballage abîmé
   - `IncompletePack` — conditionnement incomplet (ex. alvéole de 11 œufs au lieu de 12, vendue à moitié prix)
   - `Overstock` — surstock magasin / quantités excédentaires
   - `PackagingDefect666` — défauts d'emballage en lot ("produits 666")

2. **Source n°2 — Invendus frais des magasins (DLC J+1)** : produits frais à péremption imminente (date limite de consommation au lendemain), collectés quotidiennement chez les magasins partenaires.

3. **Source n°3 — Achat en gros chez les producteurs** : FoodFirst achète directement auprès de producteurs (agriculteurs, coopératives, industrie agroalimentaire) de la marchandise **non conforme à la vente** (calibre, aspect, emballage) **mais conforme à la consommation**. Stock permanent en entrepôt.

Les produits des trois sources sont stockés à l'entrepôt, préparés et livrés aux clients à prix réduit (par défaut -50%, mais le pourcentage peut être surchargé par inventaire via `DiscountPercentOverride` selon la gravité du défaut).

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
| 1 | `01_use_case.puml` | **Cas d'utilisation** | 7 acteurs (Client, Magasin, Livreur, Admin, Producteur, Stripe, FCM), ~40 use cases répartis en 5 espaces |
| 2 | `02_class_diagram.puml` | **Classes / Modèle de données** | 19 entités SQL Server : User, Address, Store, Zone, ProductCategory, ProductTemplate, StoreInventory (avec SourceType: ProducerBulk/PartnerStore + Reason: Unsellable/NearExpiry + UnsellableSubReason: DamagedPackaging/IncompletePack/Overstock/PackagingDefect666), Order, OrderItem, Payment, Delivery, DeliveryPerson, Subscription, SurpriseBoxPlan, SurpriseBoxSubscription, Supplier, BulkPurchaseOrder, Notification, TraceabilityLog |
| 3 | `03_sequence_diagrams.puml` | **Séquences (x5)** | SEQ_01: Flux commande complet, SEQ_02: Cochage magasin (invendus), SEQ_03: Abonnement récurrent, SEQ_04: Colis Surprise, SEQ_05: Achat en gros producteurs |
| 4 | `04_activity_diagrams.puml` | **Activités (x4)** | ACT_01: Workflow opérationnel quotidien (double approvisionnement), ACT_02: Cycle abonnement, ACT_03: Colis Surprise, ACT_04: Processus d'achat producteurs |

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
User                    → dbo.Users
Address                 → dbo.Addresses
Store                   → dbo.Stores
Zone                    → dbo.Zones
ProductCategory         → dbo.ProductCategories
ProductTemplate         → dbo.ProductTemplates
StoreInventory          → dbo.StoreInventories  (SourceType: ProducerBulk | PartnerStore ; Reason: Unsellable | NearExpiry ; UnsellableSubReason: DamagedPackaging | IncompletePack | Overstock | PackagingDefect666)
Order                   → dbo.Orders
OrderItem               → dbo.OrderItems
Payment                 → dbo.Payments
Delivery                → dbo.Deliveries
DeliveryPerson          → dbo.DeliveryPersons
Subscription            → dbo.Subscriptions
SurpriseBoxPlan         → dbo.SurpriseBoxPlans
SurpriseBoxSubscription → dbo.SurpriseBoxSubscriptions
Supplier                → dbo.Suppliers          (Producteurs partenaires)
BulkPurchaseOrder       → dbo.BulkPurchaseOrders (Commandes d'achat FoodFirst → Producteur)
Notification            → dbo.Notifications
TraceabilityLog         → dbo.TraceabilityLogs
```

---

## Horaires opérationnels clés

| Heure | Activité |
|-------|----------|
| En continu | Prospection producteurs, commandes d'achat en gros, réception entrepôt |
| 08h - 17h | Clients passent commande sur l'app |
| Avant 17h | Magasins cochent les invendables (focus) + invendus DLC J+1 et qualifient la raison |
| 17h - 22h | Collecte des invendables et invendus dans les magasins partenaires |
| 22h - 05h | Tri, emballage, préparation (invendables magasins + DLC magasins + stock producteurs) |
| 06h - 11h | Livraisons par zone |
| 11h - 12h | Bilan journalier + don des invendus aux associations |

## Sources d'approvisionnement

| Rang | Source | Type | Description |
|------|--------|------|-------------|
| **n°1 (focus)** | Invendables magasin | `Reason = Unsellable` | Produits consommables mais invendables en circuit normal — 4 sous-types : `DamagedPackaging` (emballage abîmé), `IncompletePack` (alvéole incomplète), `Overstock` (surstock magasin), `PackagingDefect666` (lots avec défauts d'emballage). Ressource principale en volume. |
| **n°2** | Invendus DLC magasin | `Reason = NearExpiry` | Produits frais à péremption imminente (DLC J+1) collectés quotidiennement chez les magasins partenaires. |
| **n°3** | Achat producteurs | `SourceType = ProducerBulk` | Marchandise non conforme à la vente mais conforme à la consommation (calibre, aspect, emballage). Achetée en gros directement chez les producteurs. Stock permanent en entrepôt. |

> **Pricing** : la décote par défaut est de 50% (`ProductTemplate.DiscountPercent`). Le magasin peut surcharger ce taux au niveau de chaque inventaire via `StoreInventory.DiscountPercentOverride` (ex. -30% pour un défaut cosmétique mineur, -70% pour un gros défaut). Un champ libre `ReasonNotes` permet de qualifier précisément la raison (ex. "alvéole à 11 œufs au lieu de 12").
