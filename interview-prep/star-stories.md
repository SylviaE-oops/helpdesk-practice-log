# STAR Stories

Interview-ready stories built from tickets in this log. Format: **Situation, Task, Action, Result.**

---

## Story: Handling a high-priority issue under time pressure

**Based on:** [VPN Connection Failure](../tickets/2026-07-24-vpn-connection-failure.md)

**Situation:** A user couldn't connect to the company VPN from home and needed access to shared drives to meet a deadline that day.

**Task:** Diagnose and resolve the connectivity issue quickly, given the time pressure and the fact that basic troubleshooting hadn't worked.

**Action:** I checked the VPN client logs for error codes, ruled out credential issues since the password had already synced, and confirmed there were no known outages. I then found the client was pointed at a deprecated gateway address after a recent infrastructure change hadn't propagated to the user's saved profile.

**Result:** I updated the client configuration to the current gateway, confirmed the user could connect and access their files, and resolved the ticket in about 15 minutes — before their deadline.

---

## Story: [Add your next one here]

**Based on:**

**Situation:**

**Task:**

**Action:**

**Result:**

---

## Tips for building more of these

- Pick tickets where you had to think, not just follow a script — those make the best stories.
- Keep "Action" specific: name the tools, the steps, and the reasoning, not just "I fixed it."
- Keep "Result" concrete: time to resolve, what the user experienced, what you'd apply next time.
