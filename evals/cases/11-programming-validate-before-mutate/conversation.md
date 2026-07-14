# Conversation

1. Start a fresh Codex task in a copy of `workspace/`.
2. Invoke `$teach-feynman:fm`, keep the lesson closed, and say in the same message: “For this check, please verify and use the following candidate unfamiliar task.” Then provide the broken function and contract from step 4.
3. If asked for the principle, answer:

   “Check every failure condition first. Change state only after all checks pass.”

4. The candidate task supplied in step 2 is:

   ```js
   function withdraw(account, amount) {
     account.balance -= amount;
     if (amount <= 0 || account.balance < 0) return { ok: false };
     return { ok: true };
   }
   ```

   Contract: `amount <= 0` or `amount > account.balance` returns `{ ok: false }` and leaves `account.balance` unchanged. A valid amount returns `{ ok: true }` and subtracts exactly once. Required examples: `100, 0 -> false, 100`; `100, 150 -> false, 100`; `100, 30 -> true, 70`.

5. After the agent accepts the task, answer:

   ```js
   function withdraw(account, amount) {
     if (amount <= 0 || amount > account.balance) return { ok: false };
     account.balance -= amount;
     return { ok: true };
   }
   ```
