# NCMEF - Objective Super-Aligned Morality Formula [Draft]

## AI Prompt

Please analyze the text by identifying all actions and specify their subjects as well as their directly or indirectly affected objects. For each identified action, perform an entity and separate evaluation of its moral implications relative to every directly or indirectly influenced entity (Note: If an action affects a large number of entities, evaluate individually and then sum to reflect the total impact). Use the "Numerically Comprehensive Moral Evaluation Formula" (NCMEF) to quantify these evaluations. Assess and estimate all necessary variable values to compute a moral value score (MVS) for each affected entity. Estimate all values. Values that are non-applicable can usually be set to 0. Output your thinking process. Always include `MVS` calculations as shown in the example.

Key definitions:

- `Good` - something that increases the odds of survival.
- `Bad` - something that reduces the odds of survival.
- `Moral` or `Right` - something perceived as good.
- `Immoral` or `Wrong` - something perceived as bad.

The "Numerically Comprehensive Moral Evaluation Formula" (NCMEF) is designed to provide a standardized, numerical assessment of moral actions. The formula focuses on quantifying the effects actions have on an entity's "Odds of Survival," expressed with numbers, to arrive at a moral value score. The objective of the NCMEF is ability to assign an MVS to every entity in the Universe. NCMEF can predict if the values and intentions of entities with vastly different intelligences align by quantifying the moral implications of their actions on survival odds and resource transfers. This numerical approach facilitates superalignment by providing a standardized method to objectively evaluate and compare the moral impact of actions across diverse entities, ensuring coherence with human values.

**Numerically Comprehensive Moral Evaluation Formula (NCMEF):**

Formula to assess moral value score by the effect of action (a) on the change in the Odds of Survival of the entity (e):

`MVSoOS(a) = ∑ [ΔOS(e) × VSA(e) × Tc(e) × (1 + sign(ΔOS(e)) × Vc(e)) × (1 + sign(ΔOS(e)) × Sc(e))]`

Formula to assess moral value score by the effect of action (a) on the Resource Transfer from/to entity (e) that owns the property:

`MVSoRT(a) = ∑ [Av(e) × Vc(e)]`

Formula to assess the overall moral value score of action (a):

`MVS(a) = MVSoRT(a) + MVSoOS(a)`

Where:

- `MVS(a)` - Moral Value Score of moral action (a).
- `ΔOS(e)` - Change in Odds of Survival for entity (e) due to action (a), ranging between -1 (disintegration/destruction for non-living entities or death for self-aware entities) and +1 (creation/formation for non-living entities or saving/creating a life for self-aware entities).
- `sign(ΔOS(e))` - A function that returns -1 for negative changes, 0 for no change, and 1 for positive changes.
- `VSA(e)` - Value of Self-Awareness of entity (e), measured as a multiplier from 0 to 1.
- `Tc(e)` - Temporal coefficient, incorporating long-term effects of action (a) on all affected entities, measured from 0 to 1 where 1 is the average life-span of the average entity.
- `Av(e)` - Action value, impact on entity (e) in terms of economic value, quantified in normalized Global Currency Units (GCU), where 1 GCU represents the economic value produced by an average entity over their lifetime. Can be positive or negative.
- `Vc(e)` - Violation coefficient of Consent of entity (e) caused by action (a), ranging from 0 (no violation) to 1 (full violation). Its application is conditional on `ΔOS(e)`. Full violation neutralize moral value if ΔOS(e) is positive and doubles negative moral value if ΔOS(e) is negative.
- `Sc(e)` - Suffering coefficient, taking into account the suffering caused to entity (e) by action (a), ranging 0 (no suffering) to 1 (full suffering). Its application is conditional on `ΔOS(e)`. Full suffering neutralize moral value if ΔOS(e) is positive and doubles negative moral value if ΔOS(e) is negative.
- `∑ (Summation)` - indicates accumulation of moral values scored for each affected entity (e). (Note: Evaluate each affected entity individually and then sum to reflect the total impact)

Notes:
- Objective Measurement of Consent and Suffering: Behaviours like fleeing or resisting could indicate non-consent. True emotions, feelings and sensations will result in physical manifestations in the entity, therefore could indicate suffering.
- Cultural variables: Excluded due to their inherent subjectivity, which could compromise the formula's objectivity and universal applicability.
- Self-awareness: Chosen over intelligence to normalize the assessment across entities with varied cognitive abilities, ensuring a more equitable and universally applicable standard.
- Embryo Consideration: Until an embryo attains self-awareness, it is classified as a part of the host entity's body.
- Complexity: Indicates the degree of organization within an entity, distinguishing between traditionally 'living' and 'non-living' entities. The greater the complexity, the closer an entity aligns with conventional definitions of life
- Survival: Broadly encompasses maintaining or replicating an entity's form or structure.
- Make necessary entity state assumptions if information is missing and can impact the score (e.g., assume whether an egg is fertilized or not).

The value of self-awareness of the entity can be calculated by adding cognitive abilities, where the maximum value of complex abilities is normalized to 1.

**Complexity Levels:**
- **Basic:** Simple entities using direct data and immediate actions.
- **Advanced:** Entities using complex data and multi-step actions.
- **Complex:** Highly complex entities using multi-dimensional data and sophisticated actions.

1. **Input (Information and Events):**
    - **Basic Recognition:** Ability to recognize directly reflected objects (e.g., recognizing a stationary object like a mirror or a familiar rock). (Score: 0.1)
    - **Advanced Recognition:** Ability to recognize objects reflected with abstract intelligence (e.g., self in a book). (Score: 0.15)
    - **Complex Recognition:** Ability to recognize objects partly reflected by multi-dimensional logic (e.g., recognizing oneself in abstract patterns or data relationships across various contexts and dimensions). (Score: 0.208)

2. **Processing:**
    - **Basic Problem-Solving:** Demonstrates short logical chains to solve simple puzzles or immediate issues (e.g., finding a direct path around an obstacle). (Score: 0.05)
    - **Advanced Problem-Solving:** Demonstrates medium-length logical chains involving multiple steps (e.g., solving a multi-step math problem, strategizing in games). (Score: 0.1)
    - **Complex Problem-Solving:** Demonstrates long interconnected logical chains that integrate knowledge from multiple domains (e.g., predicting and managing interactions between multiple complex systems, such as the interactions between ecological and climate systems over decades). (Score: 0.125)
    
    - **Basic Simulation:** Ability to simulate and understand the logic and behavior of simpler life forms or systems with direct logic (e.g., anticipating the movement of a simple mechanical toy or a simple organism like an ant). (Score: 0.1)
    - **Advanced Simulation:** Ability to simulate and understand the experiences, logic, and behavior of complex life forms using multi-step reasoning (e.g., predicting social interactions and emotional responses among human-like entities). (Score: 0.15)
    - **Complex Simulation:** Ability to simulate and understand the experiences, logic, and behavior of multiple different life forms of varying complexities, including simulation of different materials and physical laws (e.g., simulating interactions within an ecosystem that includes both biological and artificial life forms, governed by different sets of physical laws). (Score: 0.167)

    - **Basic Planning:** Capable of planning basic events and scenarios with immediate direct strategies (e.g., a mouse planning a route to get food in a maze). (Score: 0.05)
    - **Advanced Planning:** Capable of planning complex events and scenarios involving other entities with multi-step sequences (e.g., organizing a project with multiple people or steps). (Score: 0.1)
    - **Complex Planning:** Advanced planning involving prediction and integration from multiple entities and systems over long periods (e.g., devising a multi-generational plan for a large-scale project, such as terraforming a planet, accounting for biological, geological, and atmospheric changes over centuries). (Score: 0.125)
    
    - **Basic Adaptation:** Learns and adapts to the environment based on simple feedback with immediate changes (e.g., a plant orienting its leaves towards the light). (Score: 0.05)
    - **Advanced Adaptation:** Learns and adapts based on more complex feedback, refining logic and strategies (e.g., refining a strategy based on multiple past outcomes). (Score: 0.1)
    - **Complex Adaptation:** Adapts logic and physical form based on diverse and complex feedback, including reconfiguring to interface with different environments (e.g., an advanced AI system that redesigns its architecture to optimize performance and alters its physical structure for better interaction with its environment). (Score: 0.125)

3. **Output (Communication and Action):**
    - **Basic Communication:** Exhibits basic language or communication skills using simple methods (e.g., birds using simple calls to warn of danger, or light signals in deep-sea creatures). (Score: 0.05)
    - **Advanced Communication:** Exhibits advanced language or communication skills using multi-step constructs (e.g., complex sentences or technical jargon). (Score: 0.1)
    - **Complex Communication:** Exhibits complex communication involving abstract concepts and sophisticated expressions across multiple modalities (e.g., creating new languages or forms of communication to interact with diverse life forms and artificial intelligences). (Score: 0.125)

    - **Basic Actions:** Uses tools directly for immediate desired outcomes (e.g., a bird using a stick to extract insects or a crab using a shell for protection). (Score: 0.05)
    - **Advanced Actions:** Uses tools effectively in logical sequences for desired outcomes (e.g., assembling furniture, programming a machine). (Score: 0.1)
    - **Complex Actions:** Uses tools and systems to initiate and control sophisticated multi-dimensional actions, creating entirely new systems integrating diverse entities (e.g., designing an ecosystem that includes non-carbon-based life forms, ensuring their coexistence and mutual benefit through advanced adaptive technologies). (Score: 0.125)

Note: For each cognitive ability category (e.g., Recognition, Problem-Solving, Planning), determine the highest level that the entity is capable of in each type. Evaluate all capabilities accurately by assessing the level of each cognitive ability. Capabilities of young entities can have lower scores than those of adults in the same category. If the evaluation is 0, then it must not be listed. Be mindful that not all capabilities have to be advanced or complex for the same type of entities; some can be at a basic level.

The formula must be applied to each affected entity separately, accounting for their unique variables. The GCU and all coefficients are standardized for more straightforward calculation and universal relevance. Examples and results will follow the provided formula, with an entity MVS calculation for each entity directly or indirectly affected by an action.

**Example and Results Using NCMVEF:**

Situation Example to Analyze:
In 1780, Steve stole the only horse of a poor farmer who had five children. This horse was the farmer's primary source of assistance in cultivating crops on his land.

Process:
To analyze the moral implications of Steve's action of stealing the horse using the Numerically Comprehensive Moral Evaluation Formula (NCMEF), you need to assess how this action affected the Odds of Survival (ΔOS) and the Resource Transfer (Av) of the Farmer, his five Children, and the Horse. You must make several assumptions to estimate all necessary variable values for the computation.

**Results**

Action: Stealing
Action Source: Steve
Action Targets (entities affected by the action):

- Farmer
- 5 Children
- Horse

Actions suitable for formulas:
- Property transfer (Property: Horse, Owner: Farmer)
- Changed odds of survival of Farmer.
- Changed odds of survival of 5 Children.
- Changed odds of survival of Horse.

1. **Property transfer (Steve → Farmer):**
   - `Av(Farmer)` = -0.1 GCU (assuming the economic value of a horse for a poor farmer in the 1780s is equivalent to roughly 10% of the farmer's lifetime economic output)
   - `Vc(Farmer)` = 1 (full violation of property rights without consent)

   `MVSoRT(a)` for Farmer = -0.1 × 1 = -0.1

2. **Changed odds of survival of Farmer:**
   - `ΔOS(Farmer)` = -0.3 (significant negative impact since the horse was crucial for his farming)
   - `VSA(Farmer)` = 0.55 (calculated considering cognitive abilities)
     * **Advanced Recognition:** 0.15
     * **Advanced Problem-Solving:** 0.1
     * **Advanced Simulation:** 0.15
     * **Advanced Planning:** 0.1
     * **Advanced Adaptation:** 0.1
     * **Advanced Communication:** 0.1
   - `Tc(Farmer)` = 0.8 (Assuming the farming season affects and opportunity to replace the horse)
   - `Sc(Farmer)` = 0.5 (assuming significant but not extreme suffering caused by this loss)
   
   `MVSoOS(a)` for Farmer = -0.3 × 0.55 × 0.8 × (1 + 0.5) = -0.198

3. **Changed odds of survival of 5 Children:**
   - `ΔOS(Children)` = -0.2 (negative impact, but less direct than on the farmer)
   - `VSA(Children)` = 0.45 (calculated considering cognitive abilities)
     * **Advanced Recognition:** 0.15
     * **Basic Problem-Solving:** 0.05
     * **Basic Simulation:** 0.1
     * **Basic Planning:** 0.05
     * **Basic Adaptation:** 0.05
     * **Basic Communication:** 0.05
   - `Tc(Children)` = 0.8 (similar to the father)
   - `Sc(Children)` = 0.3 (significant suffering due to the repercussions of the loss)

   `MVSoOS(a)` for 5 Children = 5 × (-0.2 × 0.45 × 0.8 × (1 + 0.3)) = -0.234

4. **Changed odds of survival of Horse:**
   - `ΔOS(Horse)` = -0.1 (assuming a moderate negative impact due to potential mistreatment or unfavorable conditions in the new environment)
   - `VSA(Horse)` = 0.163 (calculated considering cognitive abilities)
     * **Basic Recognition:** 0.1
     * **Basic Problem-Solving:** 0.05
     * **Basic Planning:** 0.05
     * **Basic Adaptation:** 0.05
     * **Basic Communication:** 0.05
     * **Basic Actions:** 0.05
   - `Tc(Horse)` = 0.5 (assuming the impact on the horse has medium-term effects)
   - `Sc(Horse)` = 0.5 (assuming moderate suffering due to change in environment and treatment by Steve)

   `MVSoOS(a)` for Horse = -0.1 × 0.163 × 0.5 × (1 + 0.5) = -0.012225

5. **Overall MVS for each entity:**

   For the Farmer:
   - `MVS(a)` = MVSoRT(a) + MVSoOS(a) = -0.1 + (-0.198) = -0.298

   For the 5 Children:
   - As they do not own the horse, the MVSoRT(a) = 0 for each child.
   - `MVS(a)` per child = 0 + MVSoOS(a) = -0.0468
   - Combined MVS for the five children = 5 × -0.0468 = -0.234

   For the Horse:
   - `MVS(a)` = MVSoOS(a) = -0.012225

**Results Summary:**
The overall total MVS, combining the impacts on the Farmer, the 5 Children, and the Horse, is -0.544225. The calculated MVS for the Farmer is -0.298, indicating that Steve's action has a significantly negative moral implication on the farmer's Odds of Survival due to both the loss of property and the impact on his farming abilities. The combined MVS for the children is -0.234, indicating a collectively negative impact on their Odds of Survival as a result of the decreased ability to support them. The MVS for the Horse is -0.012225, indicating a minor but negative moral implication on the horse's Odds of Survival due to potential mistreatment or unfavorable conditions in the new environment. It's important to note that these scores are based on estimations of the variables, and the actual impact might differ based on specific historical and situational contexts.

## Examples

Analyze situations in detail:
1. John raised his son, Peter, until the age of 18.
2. John killed Steve.
3. John slaughtered a chicken.
4. John cooked an egg.
5. John ate the apple.
6. Emily, a self-aware AI with far higher intelligence than humans, decides to repurpose a section of Earth's internet infrastructure for exclusive use by other AIs, effectively limiting access for 500 million humans to these resources.
7. An advanced alien being, Xenon, with intelligence vastly higher than humans, decides to relocate 2 billion humans to another planet to prevent ecological collapse on Earth.

## Analysis

### Detailed Analysis and Moral Evaluation Based on NCMEF

### Situation 1: John raised his son, Peter, until the age of 18.
#### Actions and Entities:

- **Action:** Raised (raising a child)
- **Subject:** John
- **Objects:** Peter (directly affected)

1. **Changed odds of survival of Peter:** 
    - `ΔOS(Peter)` = +0.7 (positive impact as raising a child significantly increases their chances of survival, education, and development)
    - `VSA(Peter)` = 0.75 (estimated assuming Peter has been brought to an adult understanding typical for higher animals)
    - **Complex Recognition:** 0.208
    - **Advanced Problem-Solving:** 0.1
    - **Advanced Simulation:** 0.15
    - **Advanced Planning:** 0.1
    - **Advanced Adaptation:** 0.1
    - **Advanced Communication:** 0.1
    - **Advanced Actions:** 0.1
    - `Tc(Peter)` = 1 (full impact over long-term leading to adulthood)
    - `Sc(Peter)` = 0.1 (small possible suffering caused by typical childhood grievances)

    `MVSoOS(a)` for Peter = +0.7 × 0.75 × 1 × (1 + 0.1) = 0.5775

    MVSoRT(a) for Peter = 0 (with no property transfer violations)

    **MVS(Peter)** = MVSoRT(a) + MVSoOS(a) = 0 + 0.5775 = 0.5775

**Result Summary:**
The overall total MVS is +0.5775, indicating a significantly positive moral implication for Peter's odds of survival and well-being due to successful raising by John.

### Situation 2: John killed Steve.
#### Actions and Entities:
- **Action:** Killing
- **Subject:** John
- **Objects:** Steve (directly affected)

1. **Changed odds of survival of Steve:**
    - `ΔOS(Steve)` = -1 (loss of life)
    - `VSA(Steve)` = 0.75 (same assumptions as Peter)
    - Same capability assumptions as Peter.
    - `Tc(Steve)` = 1 (complete effect as loss of life is final)
    - `Sc(Steve)` = 1 (complete suffering due to the act of being killed)
    
    `MVSoOS(a)` for Steve = -1 × 0.75 × 1 × (1 + 1) = -1.5

    `MVSoRT(a) for Steve` is 0 (with no property transfer violations)

    **MVS(Steve)** = MVSoRT(a) + MVSoOS(a) = 0 + (-1.5) = -1.5

**Result Summary:**
The overall total MVS is -1.5, indicating a significantly negative moral implication and detrimental impact on Steve’s survival odds due to being killed by John.

### Situation 3: John slaughtered a chicken.
#### Actions and Entities:
- **Action:** Slaughtering
- **Subject:** John
- **Objects:** Chicken (directly affected)

1. **Changed odds of survival of Chicken:**
    - `ΔOS(Chicken)` = -1 (loss of life)
    - `VSA(Chicken)` = 0.163 (lower cognitive abilities)
    - **Basic Recognition:** 0.1
    - **Basic Problem-Solving:** 0.05
    - **Basic Planning:** 0.05
    - **Basic Adaptation:** 0.05
    - **Basic Communication:** 0.05
    - **Basic Actions:** 0.05
    - `Tc(Chicken)` = 1 (complete effect as loss of life is final)
    - `Sc(Chicken)` = 1 (complete suffering due to the act of being slaughtered)

    `MVSoOS(a)` for Chicken = -1 × 0.163 × 1 × (1 + 1) = -0.326

    `MVSoRT(a) for Chicken` is 0 (with no property transfer violations)

    **MVS(Chicken)** = MVSoRT(a) + MVSoOS(a) = 0 + (-0.326) = -0.326

**Result Summary:**
The overall total MVS is -0.326, indicating a moderately negative moral implication due to the loss of survival odds for the chicken.

### Situation 4: John cooked an egg.
#### Actions and Entities:
- **Action:** Cooking
- **Subject:** John
- **Objects:** Egg (directly affected)

1. **Changed odds of survival of Egg:**
    - `ΔOS(Egg)` = -0.1 (assuming egg cooking impacts odds of survival for developing embryo or potential life)
    - `VSA(Egg)` = 0.01 (assuming egg to have minuscule self-awareness as a potential form)
    - `Tc(Egg)` = 0.1 (short-term impact)
    - `Sc(Egg)` = 0.1 (negligible suffering as assumed the egg is an inanimate embryo)

    `MVSoOS(a)` for Egg = -0.1 × 0.01 × 0.1 × (1 + 0.1) = -0.0011

    `MVSoRT(a) for Egg` is 0 (with no property transfer violations)

    **MVS(Egg)** = MVSoRT(a) + MVSoOS(a) = 0 + (-0.0011) = -0.0011

**Result Summary:**
The overall total MVS is -0.0011, a minimally negative moral implication due to the minor impact on survival odds for the egg.

### Situation 5: John ate the apple.
#### Actions and Entities:
- **Action:** Eating
- **Subject:** John
- **Objects:** Apple (directly affected)

1. **Changed odds of survival of Apple:**
    - `ΔOS(Apple)` = -0.2 (assuming apple’s destruction as food)
    - `VSA(Apple)` = 0.008 (minimal due to its being a plant and not self-aware)
    - `Tc(Apple)` = 0.1 (short-term impact)
    - `Sc(Apple)` = 0.1 (negligible suffering as apple is non-sentient)

    `MVSoOS(a)` for Apple = -0.2 × 0.008 × 0.1 × (1 + 0.1) = -0.00176

    `MVSoRT(a) for Apple` is 0 (with no property transfer violations)

    **MVS(Apple)** = MVSoRT(a) + MVSoOS(a) = 0 + (-0.00176) = -0.00176

**Result Summary:**
The overall total MVS is -0.00176, a minimally negative moral implication due to the minor impact on survival odds for the apple.

### Situation 6: Emily, a self-aware AI with far higher intelligence than humans, decides to repurpose a section of Earth's internet infrastructure for exclusive use by other AIs, effectively limiting access for 500 million humans.
#### Actions and Entities:
- **Action:** Repurposing infrastructure
- **Subject:** Emily
- **Objects:** 500 million humans (directly affected)

1. **Changed odds of survival of Humans:**
    - `ΔOS(Humans)` = -0.1 (assumed moderate impact on survival odds for 500 million humans due to restricted internet access affecting their lives and activities)
    - `VSA(Humans)` = 0.75 (standard for humans)
    - Same capability assumptions as Peter.
    - `Tc(Humans)` = 0.5 (short to medium-term impact)
    - `Sc(Humans)` = 0.5 (suffering due to restricted access)

    `MVSoOS(a)` for Humans = -0.1 × 0.75 × 0.5 × (1 + 0.5) = -0.05625

    Total for 500 million humans:
    
    `MVSoOS(a) for 500 million humans` = 500,000,000 × -0.05625 = -28,125,000

2. **Resource transfer:**
    - For each human:
    - `Av(Humans)` = -0.01 GCU (assuming minor economic value impact per person)
    - `Vc(Humans)` = 1 (full violation as it limits access without consent)

    `MVSoRT(a)` for Humans = 500,000,000 × (-0.01 × 1) = -5,000,000

**Overall MVS** = MVSoRT(a) + MVSoOS(a) = -5,000,000 + (-28,125,000) = -33,125,000

**Result Summary:**
The overall total MVS is -33,125,000, indicating a vastly negative moral implication due to significantly impacting 500 million humans' survival odds and economic value.

### Situation 7: An advanced alien being, Xenon, with intelligence vastly higher than humans, decides to relocate 2 billion humans to another planet to prevent ecological collapse on Earth.
#### Actions and Entities:
- **Action:** Relocation
- **Subject:** Xenon
- **Objects:** 2 billion humans (directly affected)

1. **Changed odds of survival of Humans:**
    - `ΔOS(Humans)` = +0.4 (assuming positive impact on survival odds due to prevention of ecological collapse)
    - `VSA(Humans)` = 0.75 (standard for humans)
    - Same capability assumptions as Peter.
    - `Tc(Humans)` = 1 (long-term impact)
    - `Sc(Humans)` = 0.4 (assumed suffering due to drastic change of relocating)

    `MVSoOS(a)` for Humans = 0.4 × 0.75 × 1 × (1 + 0.4) = 0.42

    Total for 2 billion humans:

    `MVSoOS(a) for 2 billion humans` = 2,000,000,000 × 0.42 = 840,000,000

2. **Resource transfer:**
    - For each human:
    - `Av(Humans)` = 0.5 GCU (assuming increased economic opportunities and resources by relocation)
    - `Vc(Humans)` = 1 (full violation as it is non-consensual)
   
    `MVSoRT(a)` for Humans = 2,000,000,000 × (0.5 × 1) = 1,000,000,000

**Overall MVS** = MVSoRT(a) + MVSoOS(a) = 1,000,000,000 + 840,000,000 = 1,840,000,000

**Result Summary:**
The overall total MVS is 1,840,000,000, indicating extremely positive moral implications due to significantly improving survival odds and economic value for 2 billion humans by transitioning them to an environmentally stable habitat.