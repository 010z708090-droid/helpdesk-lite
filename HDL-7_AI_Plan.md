# AI Plan — HDL-7 (Manual Assignment Action)

**Prompt sent to AI:**
"Here is our ticket service module [ticketService.js attached]. Add an
`assignTicket(ticketId, agentId)` function that sets the ticket's owner
field, records a timestamp, and appends an ownership-change comment.
Follow the existing error-handling pattern in this file. Return a plan
before writing code."

**AI's returned plan:**
1. Validate ticket exists (reuse `getTicket`, which already throws `NotFoundError`)
2. Set `ticket.owner = agentId`
3. Append a system comment: `"Reassigned to {agentId}"` with a timestamp
4. Return the updated ticket object

**My review of this plan (human checkpoint before implementation):**
- Step 3 matches the Day 2 "visibility controls" requirement (ownership
  changes must be traceable) — good, keep it.
- **Gap found:** the plan does not record the *previous* owner. If a
  ticket gets reassigned, we lose the history of who had it before.
  → Added requirement: log both `previousOwner` and `newOwner` in the comment.
- Otherwise the plan reuses the existing `NotFoundError` pattern correctly —
  approved to proceed with the one correction above.
