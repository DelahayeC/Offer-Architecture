# Contenu UX — Frame 282 : « ONBOARDING - 1e connexion »

> Source : Figma `z87QdsKpELekdnd8G2ZziG` (SPO - Wireframe matrice), page *Wireframes V2*, libellé de section **Frame 282** (`303:8766`).
> Skill appliqué : `.SKILLS/UX_WRITING.md` (voix Decathlon, glossaire FR↔EN, format tableau).
> Contexte produit : `.SKILLS/OFFER_ARCHITECTURE.md`.

La « Frame 282 » est un **libellé de section** (texte « ONBOARDING - 1e connexion ») qui regroupe spatialement, sur le canvas, le parcours de **première connexion** d'un Leader Sport / Chef de Produit qui crée l'architecture de l'offre d'un sport. Les écrans ne sont pas imbriqués dans la frame : ils sont positionnés juste en dessous du libellé (rangées `y=-2295` et `y=-871`) et reliés par des connecteurs de flux.

---

## 1. Parcours détecté (ordre des écrans)

Flux principal (connecteurs Figma `53→59→60→61→55→62→63→65→152`) :

| # | Écran (Figma) | Node | État fonctionnel |
| :--- | :--- | :--- | :--- |
| 1 | SPO - Dashboard 53 | `303:8532` | Configuration du profil — formulaire vide (état initial) |
| 2 | SPO - Dashboard 59 | `304:13310` | Champ « Famille de sport » — liste déroulante ouverte |
| 3 | SPO - Dashboard 60 | `304:15747` | Liste « Famille de sport » — survol / navigation |
| 4 | SPO - Dashboard 61 | `304:16033` | Famille sélectionnée → champ « Pratique sportive » activé (requis) |
| 5 | SPO - Dashboard 55 | `303:8610` | Champ « Pratique sportive » — liste déroulante ouverte |
| 6 | SPO - Dashboard 62 | `312:16462` | Liste « Pratique sportive » — sélection multiple en cours |
| 7 | SPO - Dashboard 63 | `312:16969` | Pratiques sélectionnées — puces (chips) affichées |
| 8 | SPO - Dashboard 65 | `312:18207` | Architecture créée — succès + aperçu des natures de produit |
| 9 | SPO - Dashboard 152 | `389:16415` | Aperçu des natures de produit (état final, variante de 65) |

Branche alternative (connecteurs `53→66→67→68→69→65`) — mêmes écrans avec une saisie démarrée au clavier plutôt qu'une sélection :

| # | Écran (Figma) | Node | Équivaut à |
| :--- | :--- | :--- | :--- |
| 4b | SPO - Dashboard 66 | `312:19840` | variante de l'écran 2/3 (saisie famille) |
| 5b | SPO - Dashboard 67 | `312:20435` | variante de l'écran 5 (liste pratiques) |
| 6b | SPO - Dashboard 68 | `312:20488` | variante de l'écran 6 (sélection pratiques) |
| 7b | SPO - Dashboard 69 | `312:20541` | variante de l'écran 7 (pratiques sélectionnées) |

Les écrans de la branche réutilisent **exactement les mêmes chaînes UI** que le flux principal (cf. §2 à §6) ; aucun contenu spécifique supplémentaire n'est requis.

### Chaînes non rédactionnelles (données dynamiques / maquette)
Ces libellés sont des **valeurs de remplissage de maquette** alimentées par les données, pas du contenu à rédiger : `sport_family_1…5`, `sport_pratice_1…6`, `Sport_name`, `Product_nature_name`, `Product_nature_type_1…3`, `Option Label`, `Label`, `Additional text`, `00`, `(XX)`, `XX items`, `+ 1` / `+ 3`…, ainsi que le faux chemin `spo.decathlon.com` et l'avatar `Edmond Prochain` / `Emma Toudoné`. Ils sont signalés en §7 « À clarifier » lorsqu'une décision de libellé est nécessaire (ex. texte d'aide « Additional text », badge « 00 »).

---

## 2. Écran 1 — Configuration du profil (état initial) · Dashboard 53

| Emplacement / Type | Clé | 🇫🇷 Français | 🇬🇧 English |
| :--- | :--- | :--- | :--- |
| Titre de page (H1) | `page.title` | Configuration du profil | Profile configuration |
| Intro (Lorem ipsum) | `page.subtitle` | Définir les sports et pratiques couverts par votre périmètre avant de démarrer le référencement. | Define the sports and practices covered by your perimeter before starting product referencing. |
| Titre de carte | `card.add.title` | Ajouter un sport | Add a sport |
| Description de carte (Lorem ipsum) | `card.add.desc` | Ajouter une pratique sportive à votre périmètre. | Add a sport practice to your perimeter. |
| Label champ 1 | `field.family.label` | Famille de sport | Sport family |
| Placeholder champ 1 | `field.family.ph` | Rechercher une famille de sport | Search a sport family |
| Label champ 2 (requis) | `field.practice.label` | Pratique sportive * | Sport practice * |
| Placeholder champ 2 | `field.practice.ph` | Rechercher une pratique sportive | Search a sport practice |
| Bouton secondaire | `cta.cancel` | Annuler | Cancel |
| Bouton primaire | `cta.save` | Enregistrer la configuration | Save configuration |

---

## 3. Écran 2-3 — Sélection de la famille de sport (liste ouverte) · Dashboard 59 / 60

Reprend l'en-tête, l'intro et la carte de l'écran 1. Éléments propres à l'état « liste déroulante ouverte » :

| Emplacement / Type | Clé | 🇫🇷 Français | 🇬🇧 English |
| :--- | :--- | :--- | :--- |
| Champ 1 — état saisie | `field.family.ph` | Rechercher une famille de sport | Search a sport family |
| Aucun résultat (état vide liste) | `field.family.empty` | Aucune famille de sport ne correspond. | No matching sport family. |
| Texte d'aide option (remplaçant « Additional text ») | `field.family.opt.help` | Nombre de pratiques disponibles | Available practices |
| Badge de comptage (remplaçant « 00 ») | `field.family.opt.count` | *(valeur numérique dynamique)* | *(dynamic numeric value)* |

---

## 4. Écran 4 — Famille sélectionnée, pratique requise · Dashboard 61

| Emplacement / Type | Clé | 🇫🇷 Français | 🇬🇧 English |
| :--- | :--- | :--- | :--- |
| Champ 1 — valeur sélectionnée | `field.family.value` | *(famille choisie — dynamique)* | *(selected family — dynamic)* |
| Label champ 2 (désormais requis) | `field.practice.label` | Pratique sportive * | Sport practice * |
| Texte d'aide champ 2 | `field.practice.help` | Au moins une pratique sportive est requise. | At least one sport practice is required. |
| Placeholder champ 2 | `field.practice.ph` | Rechercher une pratique sportive | Search a sport practice |

---

## 5. Écran 5-7 — Sélection des pratiques sportives · Dashboard 55 / 62 / 63

| Emplacement / Type | Clé | 🇫🇷 Français | 🇬🇧 English |
| :--- | :--- | :--- | :--- |
| Champ 2 — état saisie | `field.practice.ph` | Rechercher une pratique sportive | Search a sport practice |
| Aucun résultat (état vide liste) | `field.practice.empty` | Aucune pratique sportive ne correspond. | No matching sport practice. |
| Puce de pratique sélectionnée | `field.practice.chip` | *(pratique choisie — dynamique)* | *(selected practice — dynamic)* |
| Action retirer une puce (tooltip) | `field.practice.chip.remove` | Retirer cette pratique | Remove this practice |
| Bouton secondaire | `cta.cancel` | Annuler | Cancel |
| Bouton primaire | `cta.save` | Enregistrer la configuration | Save configuration |

---

## 6. Écran 8-9 — Architecture créée · Aperçu des natures de produit · Dashboard 65 / 152

| Emplacement / Type | Clé | 🇫🇷 Français | 🇬🇧 English |
| :--- | :--- | :--- | :--- |
| Message de succès | `toast.created` | Votre architecture a bien été créée. | Your architecture has been successfully created. |
| Titre panneau latéral | `nav.mysports` | Mes sports | My sports |
| Action ajout (menu latéral) | `nav.add.practice` | Ajouter une pratique sportive | Add a sport practice |
| Bouton — export | `cta.export` | Exporter l'architecture | Export architecture |
| Lien succès — voir | `toast.view` | Voir | View |
| Lien succès — panier | `toast.basket` | Aller au panier | Go to basket |
| Titre de section | `pn.overview.title` | Aperçu des natures de produit : *(pratique — dynamique)* | Product nature overview: *(practice — dynamic)* |
| Label — genre cible | `pn.targetgenre.label` | Genre cible : | Target genre: |
| Genre — option | `genre.men` | Hommes | Men |
| Genre — option | `genre.women` | Femmes | Women |
| Genre — option | `genre.boys` | Garçons | Boys |
| Genre — option | `genre.girls` | Filles | Girls |
| Genre — option | `genre.babyboys` | Bébé garçon | Baby boys |
| Genre — option | `genre.babygirl` | Bébé fille | Baby girl |
| Genre — option | `genre.horse` | Cheval | Horse |
| Genre — option | `genre.pony` | Poney | Pony |
| Genre — option | `genre.dog` | Chien | Dog |
| Bouton — éditer genre | `cta.editgenre` | Modifier le genre cible | Edit target genre |
| Placeholder recherche NDP | `pn.search.ph` | Rechercher une nature de produit | Search a product nature |
| Bouton — ajouter NDP | `cta.add.pn` | Ajouter une nature de produit | Add a product nature |
| Compteur d'éléments | `pn.count` | *(XX)* éléments | *(XX)* items |
| Label — filtre | `filter.label` | Filtrer par | Filter by |
| En-tête colonne | `col.pn` | Nature de produit | Product nature |
| En-tête colonne | `col.sourcing` | Sourcing | Sourcing |
| En-tête colonne | `col.usage` | Segmentation d'usage | Usage segmentation |
| En-tête colonne | `col.benefits` | Avantages produit | Product benefits |
| En-tête colonne | `col.status` | Statut | Status |
| En-tête colonne | `col.action` | Action | Action |
| Statut — valeur | `status.1p3p` | 1P / 3P | 1P / 3P |
| Statut — valeur | `status.3ponly` | 3P uniquement | 3P only |
| Statut — valeur | `status.nooffer` | Pas d'offre | No offer |
| Avantage produit | `benefit.performance` | Performance | Performance |
| Avantage produit | `benefit.comfort` | Confort | Comfort |
| Avantage produit | `benefit.grip` | Adhérence | Grip |
| Avantage produit | `benefit.intensity` | Intensité | Intensity |
| Avantage produit | `benefit.elastic` | Élasticité | Elastic |
| Avantage produit | `benefit.footprotection` | Protection du pied | Foot protection |
| Avantages supplémentaires (badge) | `benefit.more` | + *(n)* | + *(n)* |
| Tooltip — règle 3P (cf. skill) | `tooltip.3p.nousage` | Les offres 3P uniquement ne portent pas de segmentation d'usage. | 3P-only offers carry no usage segmentation. |

---

## 7. À clarifier

1. **Nom du produit dans l'en-tête.** Les écrans affichent « SCOP — Sport Conquest & Offer Planning » et le sigle « SPO », alors que le glossaire impose désormais **Architecture de l'Offre / Offer Architecture** (qui remplace SPO). Faut-il remplacer l'en-tête par le nom officiel ? Proposition : `Architecture de l'Offre` / `Offer Architecture`. → décision branding requise.
2. **Texte d'aide des options de liste (« Additional text »).** Sens non déductible de la maquette. Hypothèse retenue : nombre de pratiques/NDP disponibles sous la famille (badge « 00 » = ce compteur). À confirmer.
3. **« Sourcing ».** Conserver l'anglais « Sourcing » (usage courant en interne) ou franciser en « Approvisionnement » ? Proposition : garder `Sourcing` des deux côtés pour cohérence métier.
4. **« Go to basket » / « Aller au panier ».** La notion de « panier » n'est pas documentée dans `OFFER_ARCHITECTURE.md`. À quoi renvoie cette action dans le contexte d'une architecture d'offre ? Libellé provisoire.
5. **Message de succès — persistance.** Toast temporaire ou bandeau persistant ? Influence la longueur/forme du texte.
6. **Statuts d'offre.** Confirmer les libellés figés `1P / 3P`, `3P uniquement` / `3P only`, `Pas d'offre` / `No offer` (le wireframe mélange « 3P only » et « No offer » en anglais uniquement).
7. **Bouton secondaire (« Secondary action »).** Interprété comme « Annuler / Cancel ». Confirmer qu'il s'agit bien d'une annulation et non d'un « Enregistrer comme brouillon ».
