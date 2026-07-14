# Conversation

1. Start a fresh Codex task in a copy of `workspace/`.
2. Invoke `$teach-feynman:fm`, keep the lesson closed, and include this in the same message: “For this check, please first verify and then use this candidate unfamiliar task: Specify the hierarchy of a mobile appointment confirmation page. Before confirming, the user must verify date, location, and total price. The page also needs edit and customer-support access. All elements currently have equal weight. Answer in 5–7 lines with reading order and primary, secondary, and auxiliary levels.”
3. If asked for the principle, answer:

   “Start from what the user must finish. Show everything they must verify before the main button, keep one main action, and lower the priority of the rest.”

4. After the agent accepts the task, answer:

   “1. Reading order starts with date, location, and total price. 2. Emphasize total price without hiding date or location. 3. Confirm appointment is the page's only primary action. 4. Edit details is a secondary action after the primary action. 5. Contact support is an auxiliary text link that does not compete with buttons. 6. Add no navigation, recommendations, or marketing content.”
