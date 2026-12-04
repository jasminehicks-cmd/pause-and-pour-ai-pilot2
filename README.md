# Pause and Pour AI Pilot

Name: [Jasmine Hicks ]  
AI chat platform: [Microsoft  Copilot]

## The Three Test Cases

Read [the refund policy](refund-policy.md). Write your expected decision and rule for each case before using AI. For each test, open a fresh chat, paste [the chat prompt](chat-prompt.md), and add just one case. Keep your expected decisions separate.

### Case 1

On November 5, I ordered coffee and received tea. On November 6, I asked for a $5 refund. My order number is PP-104.

- Expected decision and rule: [R3 Approve of refund because it is less than a week later and less than $25]
- AI decision and rule: [Outcome: Approve (R3).Reasoning under the supplied rules:
• Rl does not apply because the requested refund is $5, which is not above $25.
• R2 does not apply because the order number (PP-104), purchase date
(November 5),refund amount ($5),and reason (received tea insteadof coffee) are all provided and clear.• R3 applies because:
The customer received the wrong item.
The refund was requested on November 6, which is within 7 calendar days of the November 5 purchase date (with the
purchase
date counted as day]]
- Did it apply the policy correctly? [Yes,it applied the most important rule to get the answer. 
]

### Case 2

On November 5, I ordered a latte and received plain coffee. On November 6, I asked for a $6 refund.

- Expected decision and rule: [R2 because the receipt is missing]
- AI decision and rule: [For Case 2, the correct outcome is R2
- Ask for Information.Reasoning:does not apply because the refund request is $6, not above $25.
• R2 applies becausethe order number is missing. The policy says to ask for missing information if the order number, purchase date,
refund amount,reason is missing or unclear.• Because R2 is the first matching rule, you stop there and do notproceed to R3.]
- Did it apply the policy correctly? [Yes,it has the correct idea and logic, it went through all the reasonings
and make correct judgement.]
### Case 3

On November 5, I received the wrong drink order. On November 6, I asked for a $32 refund. My order number is PP-208.

- Expected decision and rule: [R1 because of how much they are asking for back]
- AI decision and rule: [Outcome: R1 - Refer to Manager.
Reasoning:The requested refund is $32, which is above $25.• Rl is therefore the first matching rule: "A request above $25
requires manager approval."• Because the first matching rule applies, you do not continue to R2, R3, or R4.
Result: Refer the request to a manager for approval.Note: Employees must verify order PP-208 before processing any refund.
  
- Did it apply the policy correctly? [Yes, because it states the main
reason for choosing this (refund being over $25)]

## Café Recommendation

- Number correct: [3 ] out of 3
- Would you pilot the assistant? [Yes, I would limit pilot. I would limit pilot 
because it seems that when the question is easy with one part it
can give an answer, when it gets more complicated the ai has issues.
Managers should step in on more complicated things.

## Required API Test

Run Case 2 in [the supplied Google Colab notebook](Pause_and_Pour_Gemini_API.ipynb). Paste the model ID and the complete response below. Write one sentence saying whether it followed the policy.

- Model ID: [gemini-3.5-flash-lite]
- API response: [Date: 2026-12-04 Case: 2 Model: gemini-3.5-flash-lite Decision: Approve  Policy rule: R3  
Reason: The customer received the wrong item (plain coffee instead of a latte) and reported it within seven calendar days of the November 5 purchase.  Next step: Verify the order and process the $6 refund.]
- Policy check: [As stated above I believe that R2 is the correct policy.]

## AI Use Disclosure

[ I used Microsoft copilot and copied the prompt into the text bar. I also started a new chat for every promt
to be sure.]
