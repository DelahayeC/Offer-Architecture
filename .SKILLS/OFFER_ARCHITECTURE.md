# Connaissance Produit & Contexte : Architecture de l'Offre Decathlon

Ce fichier sert de source unique de vérité concernant l'écosystème du produit digital **Offer Architecture** (en transition de l'ancien outil SPO. Il est conçu pour fournir un contexte complet aux contributeurs humains et aux assistants de développement IA (GitHub Copilot, Cursor, LLMs) opérant sur ce repo.

---

## 🎯 1. Vision & Sociologie Utilisateur

### Objectif du Produit
Définir les limites stratégiques et le "terrain de jeu" (*cadre de l'offre*) pour un sport ou marché donné, avant que la création des produits physiques ne commence dans les outils de référencement en aval.
Dans le process de construction de l’architecture de l’Offre de demain, les Leaders Sport auront la possibilité de définir:
- quels sports & marchés souhaitent-ils couvrir
- quelles natures de produit désirent-ils proposer au sein de leurs offres pour répondre aux besoins de chacun de ces marchés (ainsi que leur segmentation d’usage et avantages produits associés)
- de quelle manière souhaitent-ils adresser chacun de ces croisements marchés x nature de produit (à la fois en 1P (offre interne) et 3P (offre marketplace), en 3P uniquement, ou ne pas couvrir ce segment)


### Irritants Utilisateurs & Adoption
*   **Le piège du "Proxy" :** Historiquement perçu comme une tâche administrative ("demande d'accès déguisée") plutôt que comme un outil de planification stratégique.
*   **Délégation massive :** Les Patrons de Sport délèguent fortement la saisie de données aux **Chefs de Produit (CP)** ou aux **Directeurs d'Offre Internationale (DOI)**. Demain, l'accès en édition sera strictement réservé aux Leaders Sport.
*  **Hygiène de la donnée :** Des données incohérentes se sont entassées au fil des ans. Un nettoyage massif va devoir être opérer pour repartir sur des bases assainies.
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

### Ancien Modèle (SPO) vs Cible (MVP à déployer pour la première semaine de Septembre 2026)
*   **Suppression de la segmentation utilisateur :** La segmentation utilisateur (Niveau de pratique, Fréquence, Intensité) ne sera plus paramétrable macro *Sport et marché* . Cependant, niveau de pratique sera constamment attribué en coulisses (non visible par le leader sport) afin qu'à chaque produit référencé soit attribué une valeur: débutant, intermédiaire, expert, tout niveau.
*   **Segmentation d'Usage :** Déplacée vers le bas au niveau de la **Nature de Produit (NDP)** et cartographiée à partir d'un référentiel DdfS (ex : type de terrain pour les chaussures de running, conditions météo pour les vestes).

### Règles Métier Strictes & Blocages Data
Seront intégrés au sein du MVP:
*   **un élément visuel mettant en avant les Natures de Produit ne respectant pas une des conditions suivantes:**
    *0 ou 1 segmentation d’usage rattachée
    *0 à 10 AP rattachés
    *une segmentation d’usage faisant partie du référentiel de valeurs autorisées
*   **la possibilité de sauvegarder la nouvelle configuration d’une NDP si toutes les conditions ci-dessous sont respectées:**  
    *une valeur de sourcing (1P/3P ou 3P) sélectionnée
    *0 ou 1 segmentation d’usage rattachée
    *0 à 10 AP rattachés
    *une segmentation d’usage faisant partie du référentiel de valeurs autorisées

---

## 🗺️ 4. Taxonomie & Dépendances Techniques

### Cartographie DdfS (Data Dictionary for Sport)
Le produit consomme les référentiels DdfS qui est un produit interne portant toute la taxonomie mais applique des abstractions au niveau de l'UI pour contourner les problèmes de granularité :
1.  **Sur-granularité des Sports :** DdfS liste plus de 600 sports granulaires (ex: Football à 11, Football à 7, Football à 5). L'UI masque les sports inactifs (pour n'en garder que ~250) et utilise les **Groupes de sports DdfS** (ex: *sports collectifs*, *fitness*) comme premier niveau de filtre macro pour le paramétrage du périmètre utilisateur.
2.  **Sur-granularité des Natures de Produits :** Les sports portent des dizaines de lignes de NDP (ex: le Football à 11 compte 95 NDP distinctes). L'UI **doit regrouper** ces lignes en 6 catégories macro obligatoires via des accordéons ou des menus déroulants :
    *   `Textile`
    *   `Chaussant`
    *   `Accessoire`
    *   `Équipement`
    *   `Pièces détachées`
    *   `Service`

---

### 5. Environnement Digital
#Lien Figma: https://www.figma.com/design/z87QdsKpELekdnd8G2ZziG/SPO---WF-x-Maquettes-matrice?t=Rp6tizNjsTWdAPSy-0
#Lien Scrum Board JIRA: https://decathlon.atlassian.net/jira/software/c/projects/OFRARCHI/boards/19480
#Lien Maturation Board JIRA: https://decathlon.atlassian.net/jira/software/c/projects/OFRARCHI/boards/19893