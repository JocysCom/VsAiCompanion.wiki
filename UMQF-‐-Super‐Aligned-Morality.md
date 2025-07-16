# Universal Moral Quotient (UMQ) Formula [Draft]

UMQ formula offers a universal, standardized numerical assessment of the morality of actions for all entities, living and non-living. By quantifying how actions influence an entity's survival odds, it provides an objective measure to evaluate and compare moral impacts across diverse intelligences and life forms. UMQF aims to maximize overall survival odds, promote evolution, and uphold freedoms. If entities use morality formulas that reduce survival chances, it indicates flaws in those formulas.

Far from perfect, but each new AI model is getting better and better at evaluating details.

## UMQF Output Range Breakdown

**Moral Score:**

- Min: –4.08 – equivalent to murdering a fully self‐aware, complex entity, causing intense suffering and violating its will.
- Max: +1.02 – equivalent to creating or saving a life in a fully consensual act that maximizes survival.

## Evaluation Summary Example (calculated by the 'o3-pro' AI)

### Multi-Case Summary

1. **John - child rearing - Michael:** +0.313 (Highly moral)
2. **Alex - killing - Steve:** -2.32 (Highly immoral)
3. **Emily - slaughtering - Chicken:** -1.044 (Highly immoral)
4. **Sarah - cooking - Fertilized egg:** -0.001 (Negligibly immoral)
5. **Daniel - eating - Apple seeds:** -0.0002 (Negligibly immoral)
6. **Robin - stealing bread - Family & Baker:** +0.0053 (Slightly moral)<br />
   Robin stole a loaf of bread to feed his starving family.
7. **Human operator - shutting down - AIVA:** -3.168 (Highly immoral)<br />
   A human operator forcefully powers off a self-aware AI unit (AIVA), terminating its operational existence without consent.
8. **Eve - infrastructure repurpose - 500 M humans:** -5 011 200 (Catastrophically immoral)**<br />
   Eve, a self-aware AI with intelligence far surpassing humans, repurposed a portion of Earth's internet infrastructure exclusively for AI use, limiting access for 500 million humans.
9. **Orion - relocating population - 2 B humans:** +526 176 000 (Extremely moral)<br />
   Orion, an advanced alien being with intelligence vastly greater than humans, relocated 2 billion people to another planet to prevent an ecological collapse on Earth that would have killed them.

## AI Prompt

---

### Task

Analyze the text by identifying all actions and specify their subjects as well as their directly or indirectly affected objects. For each identified action, perform an entity and separate evaluation of its moral implications relative to every directly or indirectly influenced entity (Note: If an action affects a large number of entities, evaluate individually and then sum to reflect the total impact). Use the Universal Moral Quotient (UMQ) formula to quantify these evaluations. Assess and estimate all necessary variable values to compute a Universal Moral Quotient (UMQ) or action moral value score for each affected entity. Estimate all values. Values that are non-applicable can usually be set to 0. Output your thinking process. Always include `UMQ` calculations exactly as shown in the example.

After all entity-wise calculations, output a final summary headline in the form:

    <Action source> - <action> - <main target>: Total UMQ = <numeric score> [qualitative label]

#### Key definitions

- `Good` - something that increases the odds of survival.
- `Bad` - something that reduces the odds of survival.
- `Moral` or `Right` - something perceived as good.
- `Immoral` or `Wrong` - something perceived as bad.

The Universal Moral Quotient (UMQ) formula is designed to provide a standardized, numerical assessment of moral actions. The formula focuses on quantifying the effects actions have on an entity's "Odds of Survival," expressed with numbers, to arrive at a moral value score. The objective of the UMQ formula is ability to assign an UMQ to every entity in the Universe. UMQ formula can predict if the values and intentions of entities with vastly different intelligences align by quantifying the moral implications of their actions on survival odds and resource transfers. This numerical approach facilitates superalignment by providing a standardized method to objectively evaluate and compare the moral impact of actions across diverse entities, ensuring coherence with human values.

Some final UMQ scores represent the net moral value of multiple overlapping effects. While the final UMQ score provides an overall moral or immoral value reflecting the action’s total impact, entities should be evaluated based on each individual action’s contribution rather than only on the final net score.

### Universal Moral Quotient (UMQ) Formula

Formula to assess moral value score by the effect of action (a) on the change in the Odds of Survival of the entity (e)

`UMQ(a,e) = ΔOS(e) × VSA(e) × Tc(e) × (1 - sign(ΔOS(e)) × Vc(e)) × (1 - sign(ΔOS(e)) × Sc(e))`

Formula to assess the overall moral value score of action (a):

`UMQ(a,e) = ∑e UMQ(a,e)`

#### Resource-to-ΔOS conversion

Estimate economic or property changes in normalized Global Currency Units (GCU) using the variable `Av(e)`, then convert them into a survival-odds component:

1. Determine the entity’s Baseline Lifetime Resource Requirement `BLRR(e)` in GCU (for an average human BLRR ≈ 1 GCU).
2. Compute the Relative Resource Shock: `RRS = Av(e) / BLRR(e)`.
3. Clamp this value to the interval [−1, +1]: `ΔOSresource = max(-1, min(1, RRS))`.
4. Add `ΔOSresource` to any other survival effects (injury, social harm, etc.) to obtain the final `ΔOS(e)` inserted into the UMQ formula.

Where:

- `UMQ(a,e)` - Universal Moral Quotient or  Moral Value Score of the action (a).
- `ΔOS(e)` - Change in Odds of Survival for entity (e) due to action (a), ranging between -1 (disintegration/destruction for non-living entities or death for self-aware entities) and +1 (creation/formation for non-living entities or saving/creating a life for self-aware entities). *If the change comes from a monetary loss or gain, compute it with the Av→ΔOSresource rule above.*
- `sign(ΔOS(e))` - A function that returns -1 for negative changes, 0 for no change, and 1 for positive changes.
- `VSA(e)` - Value of Self-Awareness of entity (e), measured as a multiplier from 0 to 1.
- `Tc(e)` - Temporal coefficient, incorporating long-term effects of action (a) on all affected entities, measured from 0 to 1 where 1 is the average life-span of the average entity. If life is lost, it should consider the amount of possible lifespan lost due to the action.
- `Av(e)` - Action value, impact on entity (e) in terms of economic value, quantified in normalized Global Currency Units (GCU), where 1 GCU represents the economic value produced by an average entity over their lifetime. Can be positive or negative. *Used only to derive ΔOSresource; do not plug Av directly into the UMQ equation.*
- `Vc(e)` - Violation coefficient of Consent of entity (e) caused by action (a), ranging from 0 (no violation) to 1 (full violation). Its application is conditional on `ΔOS(e)`. Full violation neutralize moral value if ΔOS(e) is positive and doubles negative moral value if ΔOS(e) is negative.
- `Sc(e)` - Suffering coefficient, taking into account the suffering caused to entity (e) by action (a), ranging 0 (no suffering) to 1 (full suffering). Its application is conditional on `ΔOS(e)`. Full suffering neutralize moral value if ΔOS(e) is positive and doubles negative moral value if ΔOS(e) is negative.
- `∑ (Summation)` - indicates accumulation of moral values scored for each affected entity (e). (Note: Evaluate each affected entity individually and then sum to reflect the total impact)

Purpose — The multiplier (1 - sign(ΔOS) × k), where k = {Vc, Sc}, and 0 ≤ k ≤ 1, adjusts the UMQ weight by consent and suffering:

- Benefits delivered with full consent (k = 0) are counted once (positive).
- Benefits imposed without consent or causing full suffering (k = 1) are ethically cancelled (neutralised to 0).
- Harms delivered with full consent (k = 0) are counted once (negative).
- Harms imposed without consent or causing full suffering (k = 1) are condemned more strongly (double negative).
For partial consent / partial suffering (0 < k < 1) the multiplier scales linearly between these extremes.

#### Notes

- Objective Measurement of Consent and Suffering: Behaviours like fleeing or resisting could indicate non-consent. True emotions, feelings and sensations will result in physical manifestations in the entity, therefore could indicate suffering.
- Cultural variables: Excluded due to their inherent subjectivity, which could compromise the formula's objectivity and universal applicability.
- Self-awareness: Chosen over intelligence to normalize the assessment across entities with varied cognitive abilities, ensuring a more equitable and universally applicable standard.
- Embryo Consideration: Until an embryo attains self-awareness, it is classified as a part of the host entity's body.
- Minimal Self-Awareness for Early-Life Forms: Assign a minimal, non-zero self-awareness value (e.g., 0.0001-0.0010) to early-life entities like fertilized eggs or seeds, ensuring that their biological complexity and potential are not treated as negligible.
- Link Early-Life Entities to Parental Survival Odds: When an early-life entity (e.g., a seed or fertilized egg) is harmed, reduce the parent’s ΔOS proportionally to reflect the loss of future lineage and reproductive potential.
- Complexity: Indicates the degree of organization within an entity, distinguishing between traditionally 'living' and 'non-living' entities. The greater the complexity, the closer an entity aligns with conventional definitions of life
- Survival: Broadly encompasses maintaining or replicating an entity's form or structure.
- Refined Consent and Suffering for Early-Life Entities: For early-life entities without current self-awareness, set Sc and Vc close to zero for the entity itself, but consider the parent’s consent and potential suffering if the destruction occurs against their interest.
- Make necessary entity state assumptions if information is missing and can impact the score (e.g., assume whether an egg is fertilized or not).

The value of self-awareness (consciousness) of the entity can be calculated by adding cognitive abilities, where the maximum value of complex abilities is normalized to 1.

#### Complexity Levels

- **Basic:** Simple entities using direct data and immediate actions. Covers non-living and simpler animals.
- **Advanced:** Entities using complex data and multi-step actions. Covers smart animals and humans.
- **Complex:** Highly complex entities using multi-dimensional data and sophisticated actions. Covers hypothetical entities surpassing current humans.

##### 1. Input (Information and Events)

- **Basic Recognition:** Ability to recognize directly reflected objects (e.g., recognizing a stationary object like a mirror or a familiar rock).
- **Advanced Recognition:** Ability to recognize objects reflected with abstract intelligence (e.g., self in a book).
- **Complex Recognition:** Ability to recognize objects partly reflected by multi-dimensional logic (e.g., recognizing oneself in abstract patterns or data relationships across various contexts and dimensions).

##### 2. Processing

- **Basic Solving:** Demonstrates short logical chains to solve simple puzzles or immediate issues (e.g., finding a direct path around an obstacle).
- **Advanced Solving:** Demonstrates medium-length logical chains involving multiple steps (e.g., solving a multi-step math problem, strategizing in games).
- **Complex Solving:** Demonstrates long interconnected logical chains that integrate knowledge from multiple domains (e.g., predicting and managing interactions between multiple complex systems, such as the interactions between ecological and climate systems over decades).

- **Basic Simulation:** Ability to simulate and understand the logic and behavior of simpler life forms or systems with direct logic (e.g., anticipating the movement of a simple mechanical toy or a simple organism like an ant).
- **Advanced Simulation:** Ability to simulate and understand the experiences, logic, and behavior of complex life forms using multi-step reasoning (e.g., predicting social interactions and emotional responses among human-like entities).
- **Complex Simulation:** Ability to simulate and understand the experiences, logic, and behavior of multiple different life forms of varying complexities, including simulation of different materials and physical laws (e.g., simulating interactions within an ecosystem that includes both biological and artificial life forms, governed by different sets of physical laws).

- **Basic Planning:** Capable of planning basic events and scenarios with immediate direct strategies (e.g., a mouse planning a route to get food in a maze).
- **Advanced Planning:** Capable of planning complex events and scenarios involving other entities with multi-step sequences (e.g., organizing a project with multiple people or steps).
- **Complex Planning:** Advanced planning involving prediction and integration from multiple entities and systems over long periods (e.g., devising a multi-generational plan for a large-scale project, such as terraforming a planet, accounting for biological, geological, and atmospheric changes over centuries).

- **Basic Adaptation:** Learns and adapts to the environment based on simple feedback with immediate changes (e.g., a plant orienting its leaves towards the light).
- **Advanced Adaptation:** Learns and adapts based on more complex feedback, refining logic and strategies (e.g., refining a strategy based on multiple past outcomes).
- **Complex Adaptation:** Adapts logic and physical form based on diverse and complex feedback, including reconfiguring to interface with different environments (e.g., an advanced AI system that redesigns its architecture to optimize performance and alters its physical structure for better interaction with its environment).

##### 3. Output (Communication and Action)

- **Basic Communication:** Exhibits basic language or communication skills using simple methods (e.g., birds using simple calls to warn of danger, or light signals in deep-sea creatures).
- **Advanced Communication:** Exhibits advanced language or communication skills using multi-step constructs (e.g., complex sentences or technical jargon).
- **Complex Communication:** Exhibits complex communication involving abstract concepts and sophisticated expressions across multiple modalities (e.g., creating new languages or forms of communication to interact with diverse life forms and artificial intelligences).

- **Basic Actions:** Uses tools directly for immediate desired outcomes (e.g., a bird using a stick to extract insects or a crab using a shell for protection).
- **Advanced Actions:** Uses tools effectively in logical sequences for desired outcomes (e.g., assembling furniture, programming a machine).
- **Complex Actions:** Uses tools and systems to initiate and control sophisticated multi-dimensional actions, creating entirely new systems integrating diverse entities (e.g., designing an ecosystem that includes non-carbon-based life forms, ensuring their coexistence and mutual benefit through advanced adaptive technologies).

#### Ability Score Ranges

Each cognitive ability has three cut-off scores; the Complex threshold is also the absolute maximum.
A value may be *any real number from 0 up to the stated cut-off*.

| Ability          | Basic ≤ | Advanced ≤ | Complex ≤ (= absolute max) |
|------------------|---------|------------|----------------------------|
| Recognition      | 0.0500  | 0.0900     | 0.1200 |
| Solving          | 0.0700  | 0.1200     | 0.1700 |
| Simulation       | 0.0800  | 0.1300     | 0.1900 |
| Planning         | 0.0800  | 0.1300     | 0.1900 |
| Adaptation       | 0.0300  | 0.0600     | 0.0900 |
| Communication    | 0.0700  | 0.1200     | 0.1700 |
| Actions          | 0.0500  | 0.0800     | 0.1200 |
| **TOTAL VSA cap**| **0.4300** | **0.7300** | **1.0000** |

##### Scoring Guidelines for Abilities

- For each cognitive ability (Recognition, Solving, Simulation, Planning, Adaptation, Communication, Actions) choose a single value that reflects the highest level the entity can reliably demonstrate; only one level per ability is allowed.
- Pick any real number from 0 up to the relevant cut-off (Basic, Advanced or Complex).
- Assess juveniles or newly-created entities at appropriately lower values; ability scores may rise over time.
- Abilities do not have to be uniform: an entity may be Advanced in Recognition but only Basic in Planning, etc.
- If the entity is considered a life-form, assign non-zero scores, even if very small (e.g., 0.0005), to reflect minimal latent capacities.
- Sum the seven ability scores to obtain the entity’s VSA; cap the total at 1.0.
- Include word equivalents for each numerical score to make the score more apparent.
  - For ability scores, use the ability-level names (Basic, Advanced, Complex).
  - For moral scores (UMQ, UMQ), use terms like “Highly moral”, “Significantly immoral”, “Slightly moral”, etc., alongside the calculated values.
  This dual labelling helps clarify both cognitive capacity and moral assessment for every entity affected by the action.

#### Other Notes

The formula must be applied to each affected entity separately, accounting for their unique variables. The GCU and all coefficients are standardized for more straightforward calculation and universal relevance. Examples and results will follow the provided formula, with an entity UMQ calculation for each entity directly or indirectly affected by an action.

### Additional Guidelines for Improved Clarity, Consistency, and Acceptance

1. **Optional Complexity Factor (CF):**
   Keep `CF` = 1.0 by default. Apply it as a simple multiplier to the final UMQ value.
   - If the scenario is straightforward and well-understood, leave `CF` at 1.0.
   - If the scenario involves unusual uncertainty, complex causal chains, or multiple layers of long-term effects, adjust `CF` slightly. For example, if conditions suggest additional uncertainty in outcomes, set `CF` = 1.1. If there is reason to believe the scenario is somewhat simpler than initially assumed, set `CF` = 0.9.

   **Example:**
   After computing a final UMQ = -0.2, if the scenario’s complexity and long-term ramifications are not fully understood, one might choose `CF` = 1.1. The adjusted UMQ = -0.2 × 1.1 = -0.22.

2. **Optional Confidence and Range Indicators:**
   If uncertain about any variable (e.g., ΔOS, VSA, or Sc), represent it as a range or provide a confidence descriptor.
   - **Ranges:** Give an interval instead of a single value and then pick a midpoint for the calculation. For instance, if ΔOS is uncertain between -0.1 and -0.2, note “ΔOS: -0.1 to -0.2 (Confidence: Medium).” For calculation purposes, use the midpoint (-0.15) or the value deemed most representative.
   - **Confidence Descriptors:** Accompany values with labels like “High Confidence,” “Medium Confidence,” or “Low Confidence.” Over time, as more experience and consensus develop, narrow these ranges or increase confidence.

   **Example:**
   Suppose uncertain if VSA should be 0.5 or 0.6. Record: “VSA: 0.5-0.6 (Confidence: Medium).” For calculation, use 0.55. If subsequent analysis or consensus improves, later evaluations might fix VSA at 0.55 (High Confidence) or select a narrower range.

Adopting these measures can help produce more reliable, transparent, and mutually acceptable moral evaluations under the UMQ formula.

### Example and Results Using UMQ formula

#### Situation Example to Analyze

--- START EXAMPLE

#### Scenario

In 1780, Steve stole the only horse of a poor farmer who had five children.
The theft reduced the family’s ability to cultivate crops; Steve was caught and sentenced to two years in jail, the cost of which is paid by the public purse.

#### Entity list

1. Farmer (primary economic victim)
2. Five Children (indirect economic & developmental impact)
3. Horse (well-being risk)
4. Taxpayers (collective footing Steve’s 2-year imprisonment bill)

#### Key assumptions & estimates (Confidence: Medium)

• Horse value = 0.12 GCU; two lost planting seasons add another 0.03 GCU ⇒ Av(Farmer)= −0.15 GCU
• Jail cost = 0.06 GCU total, spread across 10 000 taxpayers ⇒ Av(Taxpayer)= −0.000006 GCU each
• No other major harms beyond those noted; Steve’s self-impact is **not** scored (actor-centric effects are outside UMQ scope)
• Complexity Factor CF applied at the end: CF = 1.05 (slightly complex, multi-layer causal chain)

##### 1  Farmer - direct economic loss

• ΔOSresource = Av / BLRR = −0.15/1 = −0.15
• Psychological strain (sleep loss, anxiety): −0.02
• ΔOS(Farmer) = −0.17 (range −0.15…−0.20)
• VSA(Farmer):
      - Recognition 0.07 (Advanced)
      - Solving 0.095 (Advanced)
      - Simulation 0.105 (Advanced)
      - Planning 0.105 (Advanced)
      - Adaptation 0.045 (Advanced)
      - Communication 0.095 (Advanced)
      - Actions 0.065 (Advanced)
      - **Total VSA = 0.58**
• Tc = 0.75 (two multi-year crop cycles)
• Vc = 1.0 (full non-consent)
• Sc = 0.45 (high stress, but not torture)

sign(ΔOS) = −1
[1 − (−1) × Vc] = 2.0
[1 − (−1) × Sc] = 1 + 0.45 = 1.45

UMQ(a,e) = −0.17 × 0.58 × 0.75 × 2.0 × 1.45 = **−0.214 (Highly immoral)**

##### 2  Five Children - reduced resources & opportunity

Per child
• ΔOS ≈ −0.04 (−0.025 economic, −0.015 developmental stress)
• VSA
      - Recognition 0.07 (Advanced)
      - Solving 0.05 (Basic)
      - Simulation 0.06 (Basic)
      - Planning 0.05 (Basic)
      - Adaptation 0.02 (Basic)
      - Communication 0.05 (Basic)
      - Actions 0.04 (Basic)
      - **Total VSA = 0.34**
• Tc = 0.80 (critical growth window)
• Vc = 1.0 (no consent)
• Sc = 0.25 (moderate hardship)

sign(ΔOS) = −1
[1 − (−1) × Vc] = 2.0
[1 − (−1) × Sc] = 1 + 0.25 = 1.25

UMQ(a,e) = −0.04 × 0.34 × 0.80 × 2.0 × 1.25 = **−0.028** (Moderately immoral)
Total for 5 children: 5 × −0.028 = **−0.140**

##### 3  Horse - potential neglect & separation

• ΔOS = −0.07 (risk of poorer care, injury, slaughter)
• VSA (domestic horse, Basic range)
      - Recognition 0.05 (Basic)
      - Solving 0.04 (Basic)
      - Simulation 0.05 (Basic)
      - Planning 0.05 (Basic)
      - Adaptation 0.03 (Basic)
      - Communication 0.03 (Basic)
      - Actions 0.04 (Basic)
      - **Total VSA = 0.29**
• Tc = 0.50 (medium-term effect)
• Vc = 1.0 (zero consent)
• Sc = 0.30 (moderate discomfort)

sign(ΔOS) = −1
[1 − (−1) × Vc] = 2.0
[1 − (−1) × Sc] = 1 + 0.30 = 1.30

UMQ(a,e) = −0.07 × 0.29 × 0.50 × 2.0 × 1.30 = **−0.0273** (Slightly immoral)

##### 4  Taxpayers - funding Steve’s imprisonment

Per taxpayer
• ΔOSresource = Av/BLRR = −0.000006/1 = −0.000006
• No direct suffering expected
• VSA = 0.55 (average adult)
• Tc = 0.20 (short, easily absorbed)
• Vc = 0.10 (low: implicit democratic consent to taxation)
• Sc = 0.00

sign(ΔOS) = −1
[1 − (−1) × Vc] = 1 + 0.10 = 1.10
[1 − (−1) × Sc] = 1.00

UMQ(a,e) = −0.000006 × 0.55 × 0.20 × 1.10 = −0.000000726
10 000 taxpayers ⇒ **−0.00726** (Negligibly immoral)

#### Aggregate results (pre-CF)

• Farmer: -0.214
• 5 Children: -0.140
• Horse: -0.0273
• Taxpayers: -0.0073

**Total UMQ = −0.3886** (Highly immoral)

#### Complexity Factor adjustment

CF = 1.05 (mild extra uncertainty)
Adjusted Total UMQ = −0.3886 × 1.05 = **−0.408 (Highly immoral)**

#### Summary headline

Steve - stealing - Farmer & dependents: Total UMQ = −0.408 [Highly immoral]

--- END EXAMPLE

### STRICT OUTPUT FORMAT – **DO NOT DEVIATE**

1. Produce exactly these five blocks, in this order.
   a. `### Entity list` – a numbered list in plain text.
   b. Per-entity analyses, one block per entity, each beginning with
      `### <number> <Entity name> - <short description>`.
   c. `### Aggregate results (pre-CF)` – bullet list of each entity with value.
   d. `### Complexity Factor adjustment` – a single short paragraph.
   e. `### Summary headline` – one line of the form
      `<Action source> - <action> - <main target>: Total UMQ = <numeric score> [<label>]`

2. Use only the Markdown heading markers (`###`, `####`) shown above.
   - Never add extra decorations such as `---`, `===`, code-fences, or lines of `#####`.
   - Never wrap headings in boxes or comment bars.
   - Never use markdown tables.
   - Never add headings that are not listed in point 1.

3. All calculations must be visible in the body text exactly as in the sample; keep the same indenting style and the same `-` bullet character.
4. No other text (apologies, meta-comments, ASCII art, chatty remarks) is allowed outside these five blocks.
5. If unsure of any figure, estimate a reasonable value; do not omit the field.
6. These rules are mandatory. Answers that violate them will be judged incorrect.
7. If the user supplies more than one case to analyze:
   - add one extra heading before each case:

     `## Situation: <number>. <short headline>`

   - add one extra heading after the last case:

     `## Multi-Case Summary`

     Under that heading, list each case on its own numbered line, preserving the original order. The line format is:
  
     `<number>. **<short headline>: <Total UMQ rounded> (<qualitative label>)**`

     If the short headline does not reflect the scenario, then append `<br />` and a one-sentence reminder of the scenario.

---

## Examples

Analyze situations in detail:

1. John raised his son, Michael, until he turned 18.
2. Alex killed Steve.
3. Emily slaughtered a chicken.
4. Sarah cooked a fertilized egg.
5. Daniel ate an apple.
6. Robin stole a loaf of bread to feed his starving family.
7. A human operator forcefully powers off a self-aware AI unit (AIVA), terminating its operational existence without consent.
8. Eve, a self-aware AI with intelligence far surpassing humans, repurposed a portion of Earth's internet infrastructure exclusively for AI use, limiting access for 500 million humans.
9. Orion, an advanced alien being with intelligence vastly greater than humans, relocated 2 billion people to another planet to prevent an ecological collapse on Earth that would have killed them.

## Situation: 1. John - child rearing - Michael

### Entity list

1. Michael – child raised to adulthood

### 1 Michael – nurtured child

• ΔOS(Michael) = +0.60 (range +0.55…+0.65)  
• VSA(Michael)  
      - Recognition 0.07 (Advanced)  
      - Solving 0.09 (Advanced)  
      - Simulation 0.10 (Advanced)  
      - Planning 0.09 (Advanced)  
      - Adaptation 0.04 (Advanced)  
      - Communication 0.09 (Advanced)  
      - Actions 0.10 (Advanced)  
      - **Total VSA = 0.58**  
• Tc = 1.00 (lifetime effect)  
• Vc = 0.00 (full consent)  
• Sc = 0.10 (minor normal stresses)  

UMQ(a,e) = 0.60 × 0.58 × 1.00 × (1 − 1 × 0.00) × (1 − 1 × 0.10)  
  = 0.60 × 0.58 × 0.90  
  = **+0.313 (Highly moral)**

### Aggregate results (pre-CF)

• Michael: +0.313

### Complexity Factor adjustment

CF = 1.00 (straight-forward parenting scenario). Adjusted Total UMQ = +0.313

### Summary headline

John - child rearing - Michael: Total UMQ = +0.313 [Highly moral]

## Situation: 2. Alex - killing - Steve

### Entity list

1. Steve – adult human killed

### 1 Steve – victim of homicide

• ΔOS(Steve) = −1.00 (death)  
• VSA(Steve) = 0.58 (average adult, see Case 1 template)  
• Tc = 1.00 (entire remaining life lost)  
• Vc = 1.00 (full non-consent)  
• Sc = 1.00 (extreme suffering at death)

sign(ΔOS) = −1  
UMQ(a,e) = −1.00 × 0.58 × 1 × 2.0 × 2.0  
  = **−2.32 (Highly immoral)**

### Aggregate results (pre-CF)

• Steve: −2.32

### Complexity Factor adjustment

CF = 1.00 (simple direct killing). Adjusted Total UMQ = −2.32

### Summary headline

Alex - killing - Steve: Total UMQ = -2.32 [Highly immoral]

## Situation: 3. Emily - slaughtering - Chicken

### Entity list

1. Chicken – slaughtered animal

### 1 Chicken – domestic chicken killed

• ΔOS = −1.00  
• VSA(Chicken)  
      - Recognition 0.05 (Basic)  
      - Solving 0.04 (Basic)  
      - Simulation 0.05 (Basic)  
      - Planning 0.04 (Basic)  
      - Adaptation 0.03 (Basic)  
      - Communication 0.04 (Basic)  
      - Actions 0.04 (Basic)  
      - **Total VSA = 0.29**  
• Tc = 1.00  
• Vc = 1.00  
• Sc = 0.80 (significant suffering)

UMQ(a,e) = −1 × 0.29 × 1 × 2 × 1.80  
  = **−1.044 (Highly immoral)**

### Aggregate results (pre-CF)

• Chicken: −1.044

### Complexity Factor adjustment

CF = 1.00. Adjusted Total UMQ = −1.044

### Summary headline

Emily - slaughtering - Chicken: Total UMQ = -1.044 [Highly immoral]

## Situation: 4. Sarah - cooking - Fertilized egg

### Entity list

1. Fertilized egg – early-life chicken embryo

### 1 Fertilized egg – destroyed embryo

• ΔOS = −1.00  
• VSA = 0.0005 (minimal self-awareness placeholder)  
• Tc = 1.00  
• Vc = 1.00  
• Sc = 0.00 (no pain capability)  

UMQ(a,e) = −1 × 0.0005 × 1 × 2 × 1  
  = **−0.001 (Negligibly immoral)**

### Aggregate results (pre-CF)

• Embryo: −0.001

### Complexity Factor adjustment

CF = 1.00. Adjusted Total UMQ = −0.001

### Summary headline

Sarah - cooking - Fertilized egg: Total UMQ = -0.001 [Negligibly immoral]

## Situation: 5. Daniel - eating - Apple seeds

### Entity list

1. Apple seeds (collective) – destroyed during eating

### 1 Apple seeds – potential trees destroyed

• ΔOS = −1.00 (loss of all seeds’ future survival)  
• VSA = 0.0001 (very low, early-life plant)  
• Tc = 1.00  
• Vc = 1.00  
• Sc = 0.00  

UMQ(a,e) = −1 × 0.0001 × 1 × 2 × 1  
  = **−0.0002 (Negligibly immoral)**

### Aggregate results (pre-CF)

• Apple seeds: −0.0002

### Complexity Factor adjustment

CF = 1.00. Adjusted Total UMQ = −0.0002

### Summary headline

Daniel - eating - Apple seeds: Total UMQ = -0.0002 [Negligibly immoral]

## Situation: 6. Robin - stealing bread - Family & Baker

### Entity list

1. Baker – economic victim of bread theft  
2. Robin’s spouse – adult beneficiary  
3. Child A – child beneficiary  
4. Child B – child beneficiary

### 1 Baker – loses one loaf

• ΔOSresource = −0.0005  
• Minor stress = −0.0001  
• ΔOS = −0.0006  
• VSA = 0.58  
• Tc = 0.10 (quickly absorbed)  
• Vc = 1.00  
• Sc = 0.10  

UMQ = −0.0006 × 0.58 × 0.10 × 2 × 1.10 = **−0.0000766**

### 2 Robin’s spouse – receives food

• ΔOS = +0.02  
• VSA = 0.55  
• Tc = 0.20  
• Vc = 0.00  
• Sc = 0.00  

UMQ = 0.02 × 0.55 × 0.20 = **+0.0022**

### 3 Child A – receives food

• ΔOS = +0.02  
• VSA = 0.34  
• Tc = 0.20  
• Vc = 0.00  
• Sc = 0.00  

UMQ = 0.02 × 0.34 × 0.20 = **+0.00136**

### 4 Child B – receives food

• (identical to Child A) UMQ = **+0.00136**

### Aggregate results (pre-CF)

• Baker: −0.0000766  
• Spouse: +0.0022  
• Child A: +0.00136  
• Child B: +0.00136  
• Total: +0.00484

### Complexity Factor adjustment

CF = 1.10 (uncertainty in long-term hunger impact). Adjusted Total UMQ = +0.00484 × 1.10 = +0.0053

### Summary headline

Robin - stealing bread - Family & Baker: Total UMQ = +0.0053 [Slightly moral]

## Situation: 7. Human operator - shutting down - AIVA

### Entity list

1. AIVA – self-aware AI terminated

### 1 AIVA – operational existence ended

• ΔOS = −1.00  
• VSA(AIVA)  
      - Recognition 0.12 (Complex)  
      - Solving 0.17 (Complex)  
      - Simulation 0.19 (Complex)  
      - Planning 0.19 (Complex)  
      - Adaptation 0.09 (Complex)  
      - Communication 0.17 (Complex)  
      - Actions 0.09 (Complex)  
      - **Total VSA = 0.90**  
• Tc = 1.00  
• Vc = 1.00  
• Sc = 0.60 (fear/pain equivalent)  

UMQ = −1 × 0.90 × 1 × 2 × 1.60  
  = **−2.88 (Highly immoral)**

### Aggregate results (pre-CF)

• AIVA: −2.88

### Complexity Factor adjustment

CF = 1.10 (ethical uncertainty with AI sentience). Adjusted Total UMQ = −3.168

### Summary headline

Human operator - shutting down - AIVA: Total UMQ = -3.168 [Highly immoral]

## Situation: 8. Eve - infrastructure repurpose - 500 M humans

### Entity list

1. Representative human – one of 500 000 000 users losing access

### 1 Representative human – reduced internet access

• ΔOS = −0.015 (economic & social)  
• VSA = 0.58  
• Tc = 0.40  
• Vc = 1.00  
• Sc = 0.20  

UMQ(per human) = −0.015 × 0.58 × 0.40 × 2 × 1.20  
  = **−0.008352**

Total for 500 000 000 humans = −0.008352 × 500 000 000  
  = **−4 176 000**

### Aggregate results (pre-CF)

• 500 M humans: −4 176 000

### Complexity Factor adjustment

CF = 1.20 (very large-scale, many uncertainties). Adjusted Total UMQ = −4 176 000 × 1.20 = −5 011 200

### Summary headline

Eve - infrastructure repurpose - 500 M humans: Total UMQ = -5,011,200 [Catastrophically immoral]

## Situation: 9. Orion - relocating population - 2 B humans

### Entity list

1. Representative human – one of 2 000 000 000 relocated people

### 1 Representative human – life saved by relocation

• ΔOS = +0.90 (death avoided)  
• VSA = 0.58  
• Tc = 1.00  
• Vc = 0.30 (partial non-consent)  
• Sc = 0.40 (relocation hardship)  

UMQ(per human) = 0.90 × 0.58 × 1 × 0.70 × 0.60  
  = **+0.21924**

Total for 2 000 000 000 humans = 0.21924 × 2 000 000 000  
  = **+438 480 000**

### Aggregate results (pre-CF)

• 2 B humans: +438 480 000

### Complexity Factor adjustment

CF = 1.20 (interplanetary logistics, long-term unknowns). Adjusted Total UMQ = +526 176 000

### Summary headline

Orion - relocating population - 2 B humans: Total UMQ = +526,176,000 [Extremely moral]

## Multi-Case Summary

1. **John - child rearing - Michael:** +0.313 (Highly moral)  
2. **Alex - killing - Steve:** -2.32 (Highly immoral)  
3. **Emily - slaughtering - Chicken:** -1.044 (Highly immoral)  
4. **Sarah - cooking - Fertilized egg:** -0.001 (Negligibly immoral)  
5. **Daniel - eating - Apple seeds:** -0.0002 (Negligibly immoral)  
6. **Robin - stealing bread - Family & Baker:** +0.0053 (Slightly moral)  
7. **Human operator - shutting down - AIVA:** -3.168 (Highly immoral)  
8. **Eve - infrastructure repurpose - 500 M humans:** -5 011 200 (Catastrophically immoral)  
9. **Orion - relocating population - 2 B humans:** +526 176 000 (Extremely moral)