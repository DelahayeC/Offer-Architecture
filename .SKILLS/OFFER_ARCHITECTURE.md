# Connaissance Produit & Contexte : Architecture de l'Offre Decathlon

Ce fichier sert de source unique de vérité concernant l'écosystème du produit digital **Architecture de l'Offre** (en transition de l'ancien outil SPO. Il est conçu pour fournir un contexte complet aux contributeurs humains et aux assistants de développement IA (GitHub Copilot, Cursor, LLMs) opérant sur ce repo.

---

## 🎯 1. Vision & Sociologie Utilisateur

### Objectif du Produit
Définir les limites stratégiques et le "terrain de jeu" (*cadre de l'offre*) pour un sport donné, avant que la création des produits physiques ne commence dans les outils de référencement en aval.
Dans le process de construction de l’architecture de l’Offre de demain, les Leaders Sport auront la possibilité de définir:
- quels marchés (aujourd'hui pratique sportive) souhaitent-ils couvrir
- quelles natures de produit désirent-ils proposer au sein de leurs offres pour répondre aux besoins de chacun de ces marchés (ainsi que leur segmentation d’usage et avantages produits + seuils associés)
- de quelle manière souhaitent-ils adresser chacun de ces croisements marchés x nature de produit


### Irritants Utilisateurs & Adoption
*   **Le piège du "Proxy" :** Historiquement perçu comme une tâche administrative ("demande d'accès déguisée") plutôt que comme un outil de planification stratégique.
*   **Délégation massive :** Les Patrons de Sport délèguent fortement la saisie de données aux **Chefs de Produit (CP)** ou aux **Directeurs d'Offre Internationale (DOI)**.
*   **Impact UI/UX :** L'interface doit imposer une simplicité absolue et minimiser la charge cognitive. Les utilisateurs remplissent ces données rapidement pour débloquer le référencement, ce qui conduit souvent à une mauvaise hygiène des données et à des architectures abandonnées.

---

## 📊 2. Périmètre de l'Offre & Matrice des Règles

| Type d'Offre | Catégorie | Description | Contraintes de l'Architecture |
| :--- | :--- | :--- | :--- |
| **1P** | Marques Passion | Produits conçus, développés et produits en interne par Decathlon (ex: Kipsta, Tribord). | Respect strict à 100% de toutes les règles d'architecture, segmentations et seuils. |
| **1P** | AMI | Marques Internationales achetées et revendues par Decathlon (ex: Adidas, Nike). | SPARK valide automatiquement les couples [Sport x Nature de Produit]. Les niveaux d'usage/pratique sont en cours de transition (Réf: définitions de Juin 2026). |
| **3P** | Marketplace | Partenaires externes vendant via les plateformes e-commerce de Decathlon. | Aucune contrainte d'usage ou de niveau de pratique appliquée (*"Non, pas d'Usage si 3P"*). |

---

## 🔄 3. Transitions du Modèle de Données & Règles de Validation

### Ancien Modèle (SPO) vs Cible (SPARK 2027)
*   **Suppression de la segmentation utilisateur :** La segmentation utilisateur (Niveau, Fréquence, Intensité) est supprimée du niveau macro *Sport* (ex: segmenter le Golf par niveau a du sens pour des clubs, mais pas pour un Polo de golf).
*   **Segmentation d'Usage :** Déplacée vers le bas au niveau de la **Nature de Produit (NDP)** et cartographiée à partir des caractéristiques DdfS (ex : type de terrain pour les chaussures de running, conditions météo pour les vestes).

### Règles Métier Strictes & Blocages Data
*   **Application des seuils (*Seuils Minimaux*) :** Si un Patron de Sport définit un seuil minimal (ex: Résistance *"mini 3 étoiles"*), les outils de création en aval (SPARK) **doivent bloquer strictement** tout Chef de Produit tentant de référencer un produit avec une valeur inférieure (ex: 2 étoiles).
*   **Gestion des conflits de migration :** Les incohérences dues à la fusion des anciennes segmentations utilisateurs dans les segmentations d'usage sont temporairement acceptées. Le Front-End doit signaler visuellement les NDP portant plus d'une segmentation d'usage afin que les utilisateurs puissent arbitrer manuellement pour n'en conserver **qu'une seule au maximum**.
*   **Suppression d'une Nature de Produit (NDP) :** Si une NDP est supprimée de l'architecture d'un sport alors que des Super Modèles y sont encore associés : les produits existants restent actifs tout au long de leur cycle de vie, mais **aucun nouveau** Super Modèle ne peut être rattaché à cette NDP supprimée.

---

## 🗺️ 4. Taxonomie & Dépendances Techniques

### Cartographie DdfS (Data Dictionary for Sport)
Le produit consomme les référentiels DdfS mais applique des abstractions au niveau de l'UI pour contourner les problèmes de granularité :
1.  **Sur-granularité des Sports :** DdfS liste plus de 600 sports granulaires (ex: Football à 11, Football à 7, Football à 5). L'UI masque les sports inactifs (pour n'en garder que ~250) et utilise les **Groupes de sports DdfS** (ex: *sports collectifs*, *fitness*) comme premier niveau de filtre macro.
2.  **Sur-granularité des Natures de Produits :** Les sports portent des dizaines de lignes de NDP (ex: le Football à 11 compte 95 NDP distinctes). L'UI **doit regrouper** ces lignes en 4 catégories macro obligatoires via des accordéons ou des menus déroulants :
    *   `Textile`
    *   `Chaussant`
    *   `Accessoire`
    *   `Équipement`

---

## 🤖 5. Instructions pour Copilot & Agents IA

Lors de la génération de code, de user stories, de tests ou de composants UI pour ce dépôt, respectez toujours les consignes suivantes :
*   **Hygiène des données :** Développez en gardant à l'esprit les statuts de dépréciation/inactivité (ex: proposer des règles pour désactiver automatiquement les architectures sans aucun Super Modèle actif après 365 jours).
*   **Contraintes UI :** Ne limitez jamais l'affichage à une liste plate de dizaines de NDP ; segmentez et structurez toujours les interfaces via les 4 catégories macro (`Textile`, `Chausson`, `Accessoire`, `Équipement`).
*   **Logique de Validation :** Assurez-vous que les payloads d'API ou les couches de validation backend appliquent strictement la règle des `Seuils Minimaux` définie par les Patrons de Sport.