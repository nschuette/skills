# Concept as input

A concept contains requirements and decisions that people already discussed.

1. If the line "Open" names a point, show the open points to the user and ask for the decisions.
   Stop until the user decides them. Reason: the plan cannot contain open questions.
2. Use each item of "Behavior" as a requirement. Use "Out of scope" for the same section of the plan.
3. Do not ask about a point with the status "Decided". Skip step 5, because the concept contains the approach.
4. If the concept already describes the code, explore the code again. Reason: the code can change after the concept.
   In step 3, check the facts and the technical part of the concept against the code.
   If a decision does not fit the code, name the contradiction and ask the user.
5. Write the path of the concept into the header of the plan.
6. Do not copy the data model, the interfaces and the error cases into the plan. Refer to the section of the concept in the change that needs it.
   Example: "Add migration for `audit_log`, see concept, Data model." Reason: `implement` reads the concept too.
7. If the user changes a decision of the concept, write the new decision into the section "Decisions" of the plan.
   Tell the user that the concept is now different. Reason: the plan applies, but other people read the concept.
