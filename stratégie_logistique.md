# Stratégie logistique — Ramassage & distribution

## Schéma logistique recommandé

Trois temps, un seul point pivot (l'entrepôt) :

```
17h-22h        22h-05h           06h-11h
─────────      ─────────         ─────────
Camionnette    Préparation       Vélos cargo
frigo          nuit              électriques
   │              │                 │
   ▼              ▼                 ▼
Magasins  →   Entrepôt   →     Clients
(collecte)    (tri + sacs       (tournée
              isothermes)        zone par zone)
```

Le cross-docking se fait à l'entrepôt — pas besoin de hubs intermédiaires en phase MVP. Cohérent avec le workflow déjà documenté (ramassage soir, prep nuit, livraison matin 6h-11h).

## Pourquoi cette répartition

### Camionnette pour la collecte uniquement

- Volume cumulé soir 5-10 magasins = trop pour un vélo cargo
- Distances inter-magasins + chaîne du froid sur 4h de tournée = camionnette frigo obligatoire
- Trajet effectué **une fois par soir**, pas en heure de pointe → la LEZ Bruxelles est tolérable

### Vélos cargo pour la distribution

- En zone dense (Ixelles, Saint-Gilles, Bruxelles centre), un vélo cargo est plus rapide qu'une camionnette sur le dernier kilomètre
- Aucun problème de stationnement / livraisons en double file
- LEZ : 0 souci, et l'image colle au positionnement anti-gaspi
- Limite réaliste : **rayon 3-5 km autour de l'entrepôt**, 10-15 commandes par tournée, autonomie froid 4-6h avec caissons eutectiques

## Flotte concrète Phase MVP (1 zone)

| Matériel | Quantité | Budget |
|---|---|---|
| Camionnette frigo occasion (Renault Master / Ford Transit Custom L2H2 frigo) | 1 | 12–18 k€ achat / 350–500 €/mois leasing |
| Vélo cargo électrique avec caisson isotherme (Urban Arrow Tender, Riese & Müller Packster, Babboe Pro) | 2 | 5–8 k€/unité neuf, 2–4 k€ occasion |
| Sacs isothermes consignés client + pains eutectiques | 50–80 sacs | ~2 k€ |
| Backup pluie battante (scooter électrique ou capote vélo renforcée) | 1 | 2–4 k€ |
| **Total flotte** | | **~25–35 k€** |

Ce budget rentre dans la Phase 1 (~55 k€) du plan financier global (75 k€ d'apports).

## Trois alternatives à considérer avant d'acheter

1. **Urbike** — coopérative bruxelloise de cyclo-logistique. Loue flottes + livreurs vélo cargo. Permet de tester sans acheter et de scaler sans investir. À comparer à du salariat propre.
2. **Cargo Cycle Belgium / Cyclable** — vendeurs locaux avec SAV et caissons isothermes sur mesure.
3. **Camionnette en location ponctuelle** (Donkey, Carrefour Cars) les 2 premiers mois pour valider avant achat — ~80 €/jour, soit ~1 800 €/mois si tournée quotidienne. Plus cher long terme mais zéro engagement.

## Points à anticiper

- **AFSCA / chaîne du froid** : sondes de température sur camionnette ET caissons vélos, traçabilité enregistrée (déjà prévu dans `TraceabilityLog.CollectedTemperature` / `DeliveredTemperature`). Sans ces données, contrôle AFSCA = arrêt.
- **Pluie Bruxelles** ~150 j/an : sacs étanches, bâches sur cargos, vestes livreurs. Ne pas sous-estimer.
- **Vélo cargo électrique = batterie** : autonomie 50-80 km, à recharger chaque nuit à l'entrepôt (prévoir 2 chargeurs).
- **Vol vélos cargo** : 7-8 k€ stationnés dehors = appât. Garage fermé entrepôt + assurance spécifique.
- **Recrutement livreurs** : compétences vélo cargo + permis B pour camionnette = profils différents. Possible de démarrer avec **1 personne polyvalente** (camionnette le soir, vélo le matin) mais c'est lourd physiquement.

## Scaling au-delà de la Phase MVP

Quand le passage de 1 zone à 3-5 communes est envisagé, deux options :

- **Option centralisée** : 2e camionnette + 5-8 vélos cargo, toujours 1 entrepôt central. Simple, mais l'entrepôt devient un goulot.
- **Option micro-hubs urbains** : boxes loués (type La Poste Mobility, Boltt) ou consigne d'épicerie partenaire pour rayonner depuis plus près des clients sans déménager l'entrepôt. Plus complexe mais plus rapide en livraison.

## Cohérence avec le modèle de données

Le schéma s'aligne sur les entités déjà en place :

- `Delivery` porte le tracking GPS temps réel (SignalR)
- `DeliveryPerson.VehicleType` permet de distinguer camionnette vs vélo cargo
- `Zone` cadre le rayon d'action des vélos cargo
- `TraceabilityLog` enregistre les températures collecte/livraison (AFSCA)
- L'itinéraire "entrepôt → commande la plus proche → la plus éloignée" déjà documenté dans `BusinessRules` reste valide pour les tournées vélo cargo
