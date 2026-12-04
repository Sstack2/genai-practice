# BendBites: Final Product Response

## Problem and primary user

BendBites is a meal-planning prototype for families in South Bend who want to manage their weekly grocery spending. Its primary user is the household member who is responsible for planning meals and buying groceries. That person needs to coordinate household size, dietary preferences, ingredients already available, and the cost of buying the remaining food.

A recipe’s ingredient cost can differ substantially from the amount someone pays at checkout. A recipe might use part of a carton of eggs or a jar of peanut butter, but the shopper must purchase a whole package. At the same time, assuming that every household starts with an empty pantry can overestimate the shopping bill. BendBites addresses both issues by separating weekly ingredient needs, pantry supplies, and quantities to purchase.

The intended benefit is a clearer plan for meals and shopping. Users can see how their choices affect an estimated grocery bill and decide whether savings from an additional store stop justify the extra driving time.

## Central user journey

The user enters household size, a weekly grocery budget, and optional dietary preferences. The prototype generates seven days of breakfast, lunch, and dinner, with ingredient quantities scaled to the household. Users can expand cooking instructions and review a consolidated grocery list.

The grocery list separates **“Needed for the week,” “Already have,” and “Buy at store.”** Users enter pantry quantities in the displayed units. The app subtracts those quantities from the weekly requirement and rounds remaining purchases to sample package sizes. For supported produce, including apples and bananas, users can enter pieces and see approximate weights and purchase quantities.

Users can also preview an extra low-cost week. The preview identifies meal replacements, compares estimated checkout costs using the same pantry quantities and store option, and displays any remaining budget gap. The user decides which menu to keep.

The store comparison presents a Kroger-only option and a Kroger + Aldi option, including estimated checkout costs and illustrative driving times. Users select an option and proceed to confirmation when the selected plan meets the budget requirement. If the budget field is empty, the app prevents generation and asks the user to enter a weekly budget.

## Features and current status

| Feature | Status | Scope and limits |
| --- | --- | --- |
| Household size and budget inputs | Functional | Quantities scale to household size. Missing budget validation prevents generation. |
| Weekly meals and cooking instructions | Functional with prepared content | Displays a seven day menu drawn from the prototype’s recipe data. |
| Dietary preferences | Partial | The interface supports preferences, but complete recipe suitability requires further review. |
| Consolidated grocery list | Functional | Uses shared ingredient data across the weekly recipes. |
| Editable pantry quantities | Functional | Subtracts supplies already at home before calculating purchases. |
| Package-based checkout estimates | Functional with sample data | Rounds remaining needs to illustrative store package sizes. |
| Apple and banana conversions | Functional with approximate assumptions | Converts pieces to estimated pounds. Actual produce size varies. |
| Extra low-cost menu suggestion | Simulated AI | Uses curated recipes and displays a comparison before selection. |
| Store comparison | Functional with illustrative data | Compares sample prices, package quantities, and driving times. |
| Live model-generated meal planning | Future possibility | The submitted prototype demonstrates the intended experience through curated menus. |
| Live pricing and navigation | Future possibilities | Current prices and driving times are illustrative. |

## AI role, intended value, and user control

The intended AI task is to suggest affordable meal alternatives using household size, budget, dietary preferences, and pantry information. The intended output is a revised weekly menu with understandable meal replacements and an estimated shopping-cost comparison. Suggestions appear while the user reviews the meal plan, before choosing a store option.

A future AI implementation could help interpret a wider range of preferences and propose combinations beyond a small recipe collection. Its value would depend on producing suitable meals while coordinating shared ingredients across the week. The current curated menus provide a limited demonstration of that experience. The existing evidence supports examining the example suggestions and interface, while live model quality remains untested.

Fixed rules remain appropriate for pantry subtraction, package rounding, and budget comparisons. These calculations need consistent, checkable results. Any future AI-generated menu would need to feed into those calculations and undergo dietary and ingredient checks.

Users retain control through editable pantry quantities, a preview of menu changes, and a choice between available plans. The interface identifies the alternative menu as a **“Simulated AI Suggestion”** and labels prices as sample estimates. It displays the remaining gap when an available plan exceeds the budget.

## Implementation overview

BendBites runs as a web-demo interface developed in Replit, with code stored in the project’s public GitHub repository. Prepared recipe and ingredient data supply the weekly menu, cooking instructions, and consolidated shopping list.

Household size determines ingredient scaling. The app totals weekly ingredient needs, subtracts pantry quantities, and calculates the remaining purchases using sample package sizes or produce-weight assumptions. It then compares the resulting checkout estimate with the budget.

The extra low-cost option uses a separate curated menu. Selecting or previewing that menu changes the recipe inputs used by the shopping calculations. Store comparison uses illustrative prices and travel information. Updating those data and reviewing recipes currently require development work.

## Evidence and product decisions

Peer feedback identified a problem with pricing only the quantities used in recipes. In the original three-person, $40 test, the split-store estimate was **$39.78**, presented as **$0.22 under budget**. With the revised purchase calculation and blank pantry fields, the estimate was **$72.61**, or **$32.61 over budget**. This changed the affordability decision and supported prioritizing package-based checkout estimates.

I preserved weekly recipe quantities and added pantry inputs because shoppers may already own some ingredients. In testing, entering 1 lb of oats against a 0.82 lb requirement marked the ingredient as covered. Entering six eggs against a 13.5-egg requirement reduced the purchase from two dozen to one dozen. Entering enough eggs to cover the full requirement reduced both store estimates by **$6.00**.

A second peer finding was that changing the budget did not change the menu. The extra-low-cost option addressed this by offering actual meal replacements. In the six-person, $60 vegetarian challenge, the revised standard split-store estimate was **$99.22**. The alternative was **$71.82**, saving **$27.40** while displaying the remaining **$11.82 gap**.

These findings provide early evidence that the prototype makes purchase assumptions visible and supports comparisons. They leave uncertainty about real-world prices, complete dietary suitability, nutritional adequacy, and ease of use across households.

The detailed checkpoint evidence is available in the following sections of the revision document:

- [Five test cases](revision.md#five-test-cases)
- [Response to peer feedback](revision.md#response-to-peer-feedback)
- [Before-and-after comparison](revision.md#before-and-after-comparison)

## Limitations and next priorities

The submitted prototype supports exploring prepared meal plans and sample shopping estimates. Its limited menus may not accommodate a household’s full preferences, and very low budgets can exceed every available option. Produce weights vary, and package sizes, prices, and travel times require verification before real-world reliance. Complete dietary suitability and nutritional adequacy remain unestablished.

The next priority would be verifying the purchasing assumptions and calculation consistency, including displayed rounding. I would then review the complete recipes and observe another person completing the revised flow. Those checks would guide whether broader meal suggestions or interface changes would provide the greatest benefit.
