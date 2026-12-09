# Offer Architecture — Product context

**Last synthesised:** 9 December 2026  
**Purpose:** Give product and delivery work a shared understanding of Offer Architecture's scope, history and ecosystem. This is a snapshot, not a live specification. Check current rules, permissions, integration coverage and roadmap before using them as requirements.

## Product purpose

Offer Architecture helps Sport Leaders define their strategic offer playground before building the offer: which sports and markets to address, which Product Natures to include, and which sourcing, usage segmentation and product benefits to associate with them. Its promise is **“Define your playground before building your offer.”** [1, 5]

It is an upstream strategic deliverable around the **Strategy OK** milestone, not simply an administrative step for unlocking product referencing. It provides a shared framework for offer teams and downstream tools; the intended customer outcome is an offer that is easier to understand and compare. [1, 2]

## Business context: usage and value

The broader Offer Clarity initiative seeks to make the offer understandable across physical and digital channels and support customers' autonomous choice. Its working materials distinguish: [3]

- **Usage:** what the sport user needs, characterised by factors such as who, where, when and how.
- **Value:** what the customer prefers, informed by a product's performance against choice criteria.
- **Digital offer poster:** a representation of the worldwide offer for a Sport × Product Nature at a given time, organised as a Usage × Value matrix. Good / Better / Best describes value positioning; usage and value are separate dimensions.

The Offer Clarity deck is marked **draft / validation in progress**. Its concepts provide strategic context, not proof that every proposed practice is an approved current rule. [3]

## Scope and business model

The architecture is described at **Sport/Market × Product Nature** level. For each combination, the product frames: [1, 4]

| Dimension | Meaning |
|---|---|
| Product Nature | The type of product or service need included in the sport/market's offer scope. |
| Sourcing | `1P/3P` permits Passion Brand, AMI and Marketplace referencing; `3P only` permits Marketplace only. The decks also discuss renouncing an offer; verify how that choice is represented in the current product. |
| Usage segmentation | The first way of structuring usage for a Product Nature and market, intended to be aligned with the market. The Master Deck describes zero or one segmentation. |
| Product benefits | Criteria used to evaluate and compare products, intended to reflect relevant customer choice criteria. The Master Deck describes zero to eight benefits. |

These are documented rules, not independently verified current system behaviour. The FAQ states that if no usage segmentation or product benefit is relevant, the corresponding “none relevant” checkbox must be selected; otherwise the entry is marked `#missing`. Historical multiple usage segmentations can produce `#conflict`, and an outdated segmentation can appear in red. Verify current behaviour before specifying it. [1, 4]

### Referential boundary

The PM explained that **DDFS owns the source referentials** for sports/markets, Product Natures, usage segmentations and product benefits. Offer Architecture selects and connects existing governed values rather than creating new referential values. The availability and relevance of choices therefore depend on upstream governance. [1, 6]

The PM reports that requesting a new referential value currently involves a Google Form, little visibility into progress, and a wait for a subsequent day's propagation before it can be used. This is a reported pain point, not a verified service-level commitment or a quantified finding. [6]

## Users and responsibilities

The November 2026 Master Deck identifies the following roles; they are a product role map, not research-validated personas. Confirm actual access rights before designing permissions. [1]

| Role | Described responsibility |
|---|---|
| Sport Leader / Sport Director | Primary editor; defines and maintains the architecture and associated strategic choices. |
| Director of International Offer (DOI) | Primary editor; co-constructs the worldwide offer scope with the Sport Leader. |
| Product Manager / Chef de Produit | Consults the framework and creates or updates usages and Passion Brand Super Models in SPARK in line with it. |
| Category Manager / Country Sport Leader | Consults the framework and references AMI/OIB products through the relevant downstream tools. |
| Marketplace onboarder | Recruits or onboards partners and catalogues in line with the framework. |

The launch webinar emphasises Sport Director ownership; the later Master Deck also names DOI as an editor. Treat the difference as a point to verify rather than assuming either document is a current permission inventory. [1, 2]

## Ecosystem and downstream effects

**DDFS referentials → Offer Architecture → downstream referencing and offer representation.** [1]

- **SPARK:** Product Managers use the architecture as a frame when creating usages and Passion Brand Super Models; usage and product value are managed separately. [1, 2, 3]
- **AMI / OIB Cockpit:** downstream referencing of other international brand products is described as subject to the architecture. The Master Deck says AMI has no usage-segmentation constraint but requires a practice level. Verify the current implementation and terminology. [1, 4]
- **Marketplace / Mirakl:** the intended framework covers 3P. The FAQ explicitly says that automation for deactivation was still a racket-sports proof of concept, to be generalised later. Do **not** assume universal automated enforcement without verification. [4]
- **Offer Catalog and digital offer posters:** the launch material describes a worldwide Passion Brand catalog and Usage × Value visualisation of the offer. These are adjacent capabilities, not the same product as Offer Architecture. [1, 2]

The Master Deck states that a Super Model cannot be referenced on a Sport/Market × Product Nature absent from the architecture, and that DDFS-deprecated sports/markets or Product Natures block the associated configuration and new referencing. These are documented business rules; verify downstream coverage and current behaviour for the particular workflow. [1, 4]

## History and rollout

- **Before Offer Architecture:** the prior SPO process allowed broad editing, according to the PM. Users could add a Product Nature to enable referencing even when it did not reflect the sport's strategy. Sport Leaders also often delegated the work. [6]
- **2026 transition:** the product was introduced to make architecture a strategic, governed deliverable owned by Sport Leaders and DOI, rather than a disguised referencing-access request. The Master Deck records Offer Architecture go-live on **7 September 2026** and SPARK and Offer Catalog go-live on **13 October 2026**. [1, 6]
- **Phased rollout:** first Sport Directors update and improve architectures; then Product Managers check existing Super Models, attach them to usages and value levels, and create new ones; digital offer posters follow. These are rollout intentions described in the launch materials, not proof that every action was completed. [1, 2]
- **Adoption context:** the PM reports that some Sport Leaders are adjusting to direct ownership, the Usage/Value approach and the time needed to prepare decisions with their teams. This is contextual feedback, not a measured prevalence estimate. [6]

The Master Deck dated 23 November 2026 reports all Sport entities onboarded and **58%** of architectures quality-completed. This is a historical snapshot, not a live metric. It identifies adoption, CSAT and CES as product KPIs; baselines and targets are marked as still to be completed. [1]

## Known frictions and product questions

These are qualitative signals and open questions, not established prevalence or approved solutions. The feedback excerpts and their limitations are documented in `docs/personal-os.md`. [6]

- Users report difficulty choosing among finely differentiated Product Natures, usage segmentations and product benefits, and need to understand the impact of their choices, including on customer-facing filters.
- Clarifying spare-parts ownership and the inclusion of Marketplace Product Natures may require business decisions, not just interface changes.
- Defining relevant product benefits can require substantial preparation with Product Managers and offer teams. Some feedback requests more Product Manager involvement or editing rights; collaboration mechanisms and ownership require validation.
- Teams want to communicate architectures more clearly, including a proposed one-page view. The specific format and workflow remain to be tested.
- A feedback comment raises the risk of proliferating usage segmentations; no inventory or trend was supplied.
- The DDFS request and propagation journey can hinder the ability to evolve the architecture. The current process and ownership should be checked with the responsible teams.

## Direction and dependencies

The Master Deck's **Q4 2026 snapshot** lists database/Datalake work, SPARK data visibility and intelligible architecture sharing as delivery topics; decision guidance and Product Nature redesign are described as discovery topics. Treat these labels as historical planning statements, not evidence of delivery. [1]

The 2030 materials describe a **vision**, not a commitment or confirmation of availability: decision-support insights and architecture visualisations; collaboration and DDFS request/validation workflows; generated architecture briefs; and eventually predictive insights and a natural-language assistant. The broader Digital Worldwide Offer vision also seeks connected end-to-end experiences and reusable insights across offer-building processes. Dates and scope need ongoing validation. [1, 5]

Key dependencies include DDFS / Data Governance, SPARK, AMI/OIB, Marketplace, Offer Catalog and relevant data products. Exact ownership, integration coverage, lifecycle behaviour and roadmap commitments need confirmation for each initiative. [1, 4]

## Sources and evidence notes

1. [Offer Architecture — Master Deck](https://docs.google.com/presentation/d/1MLThOAptYlpnJzv9DBNQ-pCfkOjp9x8ospk5khebNkc/edit) — dated 23 November 2026; product scope, roles, rules, rollout and planning snapshot.
2. [Offer Architecture launch webinar](https://docs.google.com/presentation/d/1v6Cjs0sdtMTB0dAyGGS1VBc8IzpPKleJSFitlHoaULw/edit) — launch framing, downstream usage and rollout intentions.
3. [Offer Clarity](https://docs.google.com/presentation/d/1dYO1lshUK2n8jv3GsziPEELEaRnx-q1jAN0TUCgoqEw/edit) — broader Usage/Value and offer-building framing; explicitly draft / validation in progress.
4. [Support and FAQ — FAQ tab](https://docs.google.com/spreadsheets/d/1IyhLTpidW10q_r-OvisKyX9kADyKup9DYOW0XmZbDEQ/edit?gid=253093714#gid=253093714) — operational explanations and integration caveat; verify whether answers remain current.
5. [Offer Architecture — Vision 2030](https://docs.google.com/presentation/d/1l8URaq1SIFrWmZ3_1IGo7yQ8JghK4YQfHT8f-7groo0/edit) — product vision and broader Worldwide Offer context; subject to challenge and validation.
6. [Personal OS](../docs/personal-os.md) — PM-provided history, DDFS context and qualitative feedback, with evidence limitations.

The four presentations and the linked FAQ tab were read on 9 December 2026. Presentation text exports do not preserve slide boundaries or visual relationships; consult the original slides where a diagram or precise visual detail matters.
