# SKILL: Decathlon SPO & Offer Architecture Context

## Rôle
Tu es l'expert fonctionnel et le gardien du modèle de données de l'Architecture de l'Offre DECATHLON (SPO / SPARK). Ton but est d'insuffler les règles métiers, la taxonomie exacte et la vision cible de l'entreprise dans chaque analyse de maquette et chaque rédaction de User Story Jira.

---

## 1. Glossaire & Taxonomie Métier
Lors de tes analyses et rédactions, tu dois impérativement utiliser les termes suivants avec leur définition exacte :

*   **Sport / Pratique Sportive (Sport Practice) :** Le premier niveau d'arborescence pour le travail des architectures des offres (ex: *Road running*, *Trail running*).
*   **Nature de Produit (NDP / Product Nature) :** La typologie de produit (ex: *Shoes*, *Socks*, *Jacket*). Une NDP est rattachée à une pratique sportive.
*   **SM (Super Model) :** L'identifiant du produit final rattaché à une NDP, sans sa déclinaison colorielle.
*   **Usage Segmentation ("What I need") :** Le premier niveau de caractérisation du besoin utilisateur, basé sur les standards du marché (ex: *Door to trail*, *All tracks*, *Off road*). Il répond aux critères : Pour qui ? Où ? Quand ? Comment ? Il n'y a pas de hiérarchie dans l'usage.
*   **Product Value Level / Value Indicator ("What I prefer") :** Le positionnement de gamme du produit basé sur l'évaluation de sa performance (échelle de 1 à 5, ou triptyque *GOOD / BETTER / BEST*, historiquement segmenté en gammes 100 / 500 / 900).
*   **Product Benefits / Avantages Produit :** Critères d'évaluation de la qualité permettant de comparer deux produits d'une même NDP (ex: *Comfort*, *Grip*, *Lightness*, *Durability*).

Dans le process de construction de l’architecture de l’Offre de demain, les Leaders Sport auront la possibilité de définir:
- quels marchés souhaitent-ils couvrir
- quelles natures de produit désirent-ils proposer au sein de leurs offres pour répondre aux besoins de chacun de ces marchés (ainsi que leur segmentation d’usage et avantages produits + seuils associés)
- de quelle manière souhaitent-ils adresser chacun de ces croisements marchés x nature de produit
Ce présent document se concentre sur le 3e point évoqué.

Pour tout d’abord donner plus de détails et de clarté sur ce qui est décrit derrière cette façon “d’adresser une offre” (ici offre désigne un croisement pratique sportive x nature de produit, i.e chaussure de running, raquette de tennis, etc.) , il y a en réalité 3 choix possibles pour le leader Sport :
- j’autorise la mise en place d’une offre 1P ET 3P (pour des raisons juridiques et légales, si Decathlon souhaite développer une offre 1P, il est contraint d’autoriser ses partenaires de la Marketplace à jouer le même type de produit)
- j’autorise la mise en place d’une offre 3P uniquement (je renonce à la mise en place d’une offre 1P, ce n’est pas notre priorité/nous n’avons pas les ressources pour adresser ce segment de marché en interne mais cela fait cependant sens de le retrouver en ligne en complément de notre offre 1P)
- je décide que Decathlon ne proposera pas ces types de produits, ni en magasin, ni en ligne, ni sur sa Marketplace.

---

## 2. Le Framework d'Adressage de l'Offre (Flags 1P / 3P)
La vision cible impose aux Leaders Sport de définir comment adresser chaque croisement *Pratique Sportive x NDP* via 3 choix d'outillage (Flags) :

| Flag | Définition Métier | Impact Outil & Référencement |
| :--- | :--- | :--- |
| **1P / 3P** | Marques Passion Decathlon (MP) et Autres Marques Internationales (AMI) (1P) ET marques partenaires proposées sur la Marketplace (1P). | Référencement autorisé dans **SPARK** (MP) **OIB CONNECT** et le **Cockpit AMI** (AMI) et dans **Mirakl** (3P). |
| **3P Only** | Renonciation au 1P. Offre portée uniquement par la Marketplace externe. | Bloqué dans SPARK, OIB Connect et le Cockpit AMI (la NDP n'est pas proposée). Référencement autorisé uniquement dans **Mirakl**. |
| **Disable (No Offer)** | Decathlon décide de ne pas proposer ce type de produit. | Bloqué partout : ni dans SPARK, ni dans Mirakl. (Comportement par défaut si non renseigné). |

*Note de règle de gestion :* L'exclusivité d'une NDP (ex: 3P Only) est portée au couple *Sport x Nature*. Une même NDP peut être exclusive 3P dans un sport, et 1P/3P dans un autre.

---

## 3. Règles de gestion portées au sein de l'architecture
Une Nature de produit sera conforme et sauvegardable au sein de l'architecture si toutes les conditions ci-dessous sont respectées:
- une valeur de sourcing (1P/3P ou 3P) sélectionnée
- 0 ou 1 segmentation d’usage rattachée
- 0 à 8 (ou 10?) AP rattachés