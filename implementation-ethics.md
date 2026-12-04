# BendBites: Implementation and Ethics Reflection

## Product judgment

I chose household grocery budgeting because meal planning involves several well-planned and monetary decisions that can become difficult to manage together. A household needs enough food for the week, meals people will eat, and a shopping bill they can afford. They also needs to account for ingredients already at home so that they don't overspend. I wanted BendBites to bring those decisions into one, easy experience.

Initially, I focused on connecting recipes, a consolidated grocery list, and store comparisons. Peer feedback changed my understanding of what a useful budget estimate required. A reviewer pointed out that pricing thirteen and a half eggs could make sense as a recipe calculation, but the shopper would need to purchase a whole carton. The interface could, therefore, give a total that is too precise and end up understating the money needed at checkout.

I prioritized correcting that calculation and adding an extra low-cost menu. I also considered feedback about text and scrolling, but retained the current layout for the checkpoint. Given the available time, I considered the relationship between purchases and the budget more consequential than further visual changes.

The tight-budget tests also helped me define the product’s responsibility. I did not expect every available menu to meet every possible budget as that would not be realistic. I wanted the app to show its estimate honestly, offer a cheaper alternative when available, and explain the remaining gap. This made budget handling a question of communicating constraints as well as suggesting meals.

## Building with AI and exercising judgment

I used ChatGPT to organize my ideas and peer feedback into development prompts for Replit Agent. This helped me describe related changes concisely, including pantry inputs, package rounding, produce conversions, and comparisons between menus. Replit Agent implemented the requested changes, while I reviewed the resulting experience through manual tests.

My judgment mattered when adapting the package-pricing suggestion. My original reason for displaying weekly ingredient quantities was to help people account for food already at home. I did not want package rounding to obscure that information. I therefore requested separate fields for weekly need, existing supplies, and purchases. The app now subtracts pantry quantities before calculating the packages needed.

I also noticed a mismatch between the units people commonly use and the units used for pricing. Someone may know they have two bananas without knowing their weight in pounds. I requested approximate conversions so users could enter pieces and receive an estimated shopping quantity. This improved the way the interface represented the task, but introduced another assumption that needed checking. I still need a documented basis for the apple and banana weights.

AI assistance accelerated implementation, but a convincing response did not establish that the resulting feature worked correctly. The original vegetarian substitutions included awkward names and instructions, and produce conversions could appear more certain than their assumptions justified. These examples showed me why I needed to inspect the output, clarify my intent, and test observable behavior.

## Course concept 1: Over-reliance on AI

The first course concept I connect to BendBites is **over-reliance on AI**. Users may place too much confidence in an output when it appears precise, particularly when a total is displayed to the cent and marked as within budget. This risk matters for households with little flexibility in their grocery spending. An understated estimate could lead someone to choose a plan that requires more cash than expected.

The three-person, $40 test made this risk concrete. The original split-store estimate was $39.78, which appeared to fit the target. After the purchasing revision, the estimate with an empty pantry was $72.61. The underlying distinction between recipe use and whole-package purchases changed the decision the interface encouraged.

The safeguard I demonstrated combines package-based purchase calculations, editable pantry quantities, and a visible budget gap. Having enough eggs at home reduced both store estimates by $6.00. This provided evidence that the pantry input affected the shopping estimate. The app also displayed an unmet budget when the alternative menu exceeded the target.

Risk remains because the prices and package sizes are illustrative. Approximate produce weights introduce additional variation. The tests demonstrate behavior under sample assumptions, and real-world accuracy still requires verified data. I learned that transparency needs to appear in the calculation and decision flow as well as in the surrounding explanation.

## Course concept 2: Human oversight

The second course concept is **human oversight**. BendBites allows users to enter dietary preferences, which may encourage them to assume that all suggested ingredients and instructions meet those preferences. A vegetarian label can create frustration if a recipe includes an unsuitable ingredient. A person relying on an unverified restriction setting for a health-related need could face more serious consequences.

The earlier awkward vegetarian substitutions showed that changing a label or replacing a word was insufficient to establish a coherent recipe. The extra-low-cost menu uses curated recipes, and its preview makes replacements visible. Users can review the suggestions and decide whether to accept them. This creates an opportunity for oversight, although the preview alone does not establish dietary suitability.

My evidence is strongest for the displayed menu comparison and cost difference. In the six-person, $60 challenge, the extra-low-cost option reduced the split-store estimate from $99.22 to $71.82. That result supports the claim that the example menu reduced the estimated bill. It leaves open whether every recipe is suitable, nutritionally adequate, or acceptable to the household.

If I continued development, I would review recipes at the ingredient and instruction level before expanding the available restrictions. Any future generative model would also need checks connecting its suggestions to validated ingredients and purchasing calculations. Users should retain the ability to inspect and reject a suggestion, while the product should communicate the scope of the dietary support it has actually verified.

## Trade-offs and unresolved issues

The extra-low-cost menu illustrates a trade-off between spending and meal variety. Reusing ingredients may reduce the number of packages needed, but households may find a repetitive menu less appealing. The current tests show the estimated savings, while acceptance of the meals remains uncertain.

Store comparison introduces another trade-off. Savings must be considered alongside extra driving time and the household’s ability to visit another store. Two reviewers valued seeing those quantities together. However, the driving times are illustrative, and the prototype has not established whether the suggested trips work for different transportation circumstances.

These limitations shaped how I describe the product. The submitted version demonstrates a curated experience with working calculations. A broader claim about reliable, personalized AI meal planning would require evidence beyond the checkpoint tests.

## Entrepreneurial learning and connection to ESTEEM

The main entrepreneurial lesson I learned was that an appealing feature can solve only part of the user’s problem. Connecting meals to ingredient costs initially seemed useful, but feedback exposed the difference between an ingredient estimate and a shopping bill. I needed to examine the decision the user would make from the output and whether the product gave them the information required for that decision.

This applies to my capstone project. Physician interviews can reveal different explanations for an unmet need, such as insufficient treatment response or difficulty managing multiple inflammatory conditions. Those possibilities could imply different priorities. As with BendBites, I need to investigate the assumptions behind a proposed solution and describe what the available evidence supports.

Building BendBites also taught me that AI can help me move quickly while increasing the importance of my own judgment. I remained responsible for defining the problem, interpreting feedback, identifying unsupported assumptions, and deciding which revisions mattered. If I continued the project, I would focus first on verified purchasing data and another person’s experience with the revised flow. Those steps would help determine whether broader AI functionality would address the next meaningful user need.
