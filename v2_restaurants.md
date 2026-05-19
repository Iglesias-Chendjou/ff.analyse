# V2 — Extension restaurants (idée en pipeline)

> **Statut** : idée validée comme intéressante, mais reportée. À reprendre une fois le V1 stabilisé (≥ 100 commandes/jour, MVP rentable sur 1 zone).

## Concept

Les restaurants partenaires publient sur la plateforme FoodFirst leurs plats invendus à **-50 % du prix carte**. Le client commande et paie en ligne. **FoodFirst ne livre que les commandes déjà payées** — aucun stock de plats préparés n'est jamais détenu par FoodFirst.

Différenciateur par rapport au V1 : c'est un modèle **marketplace pure** sans risque de stock, pas un modèle "collecte + redistribution".

## Pourquoi l'idée est intéressante

- ✅ **Zéro risque stock** — pas de plat perdu, pas de coût d'achat upfront
- ✅ **Cash flow positif par design** — le client paie avant que FoodFirst engage le resto et le livreur
- ✅ **AFSCA simplifié** — FoodFirst n'est pas dépositaire, juste transporteur ; responsabilité sanitaire réduite
- ✅ **Différenciation vs Too Good To Go** — TGTG fait uniquement du pickup, FoodFirst livrerait à domicile (cible : familles, télétravailleurs, soirs de pluie, mobilité réduite)
- ✅ **Cohérence narrative** — "FoodFirst anti-gaspi sous toutes ses formes" (magasin + producteur + resto)

## Pourquoi c'est plus dur qu'il n'y paraît

### Le problème de la fenêtre logistique
Un plat préparé doit être récupéré et consommé **dans l'heure**. Le workflow V1 actuel (collecte 17h-22h → prep nuit → livraison 6h-11h) **ne s'applique pas**. Il faudrait :
- Des livreurs en stand-by (modèle Deliveroo)
- Un dispatcher temps réel pour assigner les courses au vol
- Une stack tech additionnelle (extension de SignalR + algos de routing)

→ C'est une **deuxième opération logistique en parallèle**, pas une simple extension.

### L'économie est tendue
Hypothèses : plat original 16 € → vendu 8 € → commission FoodFirst 20 % = 1,60 € + frais livraison 3,99 € = **5,59 € de revenu**.

| Modèle | Coût livraison | Marge par commande | À 100 cmds/jour |
|---|---|---|---|
| Livraison instantanée 1-1 | ~5 € | ~0,5 € | ~1 100 €/mois ❌ |
| Livraison batching (1 livreur, 3 commandes en 30 min) | ~1,70 € | ~3,90 € | ~8 500 €/mois ✅ |

→ Le modèle **ne marche que si les livraisons sont groupées (batching)**. Et le batching exige une densité forte (50+ commandes/heure dans un rayon de 1 km).

→ **Catch-22** : il faut beaucoup de clients pour rentabiliser, mais il faut un service rentable pour acquérir beaucoup de clients.

### Aucun acteur majeur n'a réussi le modèle
- **Karma** (Suède), **OptiMiam**, **Save Eat** — modèle identique mais **pickup uniquement, pas de livraison**
- **Deliveroo / Uber Eats** ont la flotte mais **n'ont jamais lancé d'onglet "anti-gaspi"** sérieux

→ Signal que le modèle est dur. Soit opportunité ratée par les acteurs en place, soit barrière économique réelle.

## Variantes à tester

### Variante 1 — Créneaux de livraison groupés ⭐ la plus prometteuse
Au lieu de "livraison instantanée", proposer des **créneaux** : "Commandez avant 17h30, livraison entre 19h et 19h30 dans votre quartier". Groupage 5-10 commandes par tournée vélo cargo.
- ✅ Réutilise la flotte V1 existante
- ✅ Mutualise les coûts → marge OK
- ✅ Cohérent avec le workflow déjà en place (juste accéléré à J au lieu de J+1)
- ❌ Le plat doit pouvoir attendre 1-2h → exclut le chaud frais, OK pour froid / à réchauffer

### Variante 2 — Pickup + livraison optionnelle (hybride TGTG)
Le client choisit : pickup gratuit OU livraison à +3,99 €. Permet d'apprendre quel % choisit la livraison avant d'investir en flotte dédiée resto.

### Variante 3 — Resto = appoint sur la tournée magasin existante
Si un magasin partenaire a un rayon traiteur / plats du jour (Carrefour Market, Delhaize), intégrer ces invendus dans la tournée du soir V1. Pas de nouvelle logistique → quasi gratuit à tester.

## Recommandation

1. **Pas en V2 immédiate**. Le V1 doit être stabilisé d'abord (≥ 100 cmds/jour, 6 mois de rentabilité sur 1 zone, équipe consolidée).
2. **Démarrer par la Variante 3** (resto en appoint sur tournée magasin) — quasi gratuit, mesure la demande.
3. **Si Variante 3 valide** : lancer un pilote Variante 1 (créneaux groupés) sur 1 commune dense, 5 restos partenaires, 1 livreur dédié pendant 3 mois. KPIs à fixer avant : nombre de commandes/jour, panier moyen, taux de batching effectif, marge brute par commande.
4. **Éviter la livraison instantanée 1-1**. Même Deliveroo ne la rentabilise pas malgré des subventions massives.

## Quand revenir dessus

Conditions de déclenchement (à valider toutes) :
- [ ] V1 stabilisé sur 1 zone avec ≥ 100 commandes/jour
- [ ] Marge brute V1 ≥ +10 k€/mois sur 6 mois consécutifs
- [ ] Équipe ≥ 3 personnes hors fondateurs
- [ ] Trésorerie ≥ 6 mois de runway
- [ ] Demande client identifiée (ex. NPS sur la question "souhaiteriez-vous des plats restos invendus dans le catalogue ?")

## Implications sur le modèle de données

Si la V2 est lancée, le modèle actuel s'étend simplement :
- Nouvelle entité `Restaurant` ou réutilisation de `Store` avec un nouveau type (à arbitrer)
- Nouveau type sur `ProductTemplate` ou nouvelle entité `Dish` (plat préparé)
- `StoreInventory.Reason` peut accueillir une 5ᵉ valeur : `PreparedMeal` (ou nouveau champ dédié)
- Workflow `Order` reste compatible, mais avec une fenêtre de livraison resserrée (champ `DeliverySlot` à ajouter)

À redessiner précisément le moment venu.
