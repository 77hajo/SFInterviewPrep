# SFIP-17 — [APEX-1] Trigger handler pattern
**Epic:** Apex Backend | **Difficulty:** Medium | **Time limit:** 30 min

## Problem
Write an Opportunity trigger using the trigger handler pattern
(trigger body delegates to a separate handler class).

Requirements:
- Prevent `CloseDate` being set in the past on **before insert**
- On **after update**, if `StageName` changes to `Closed Won`, create a follow-up Task
  assigned to the Opportunity owner (Subject: "Follow up with customer")

## Acceptance Criteria
- [ ] Trigger body contains no business logic (only handler calls)
- [ ] Handler class is separate: `OpportunityTriggerHandler`
- [ ] Bulkified — works for 200 records in a single transaction
- [ ] No SOQL or DML in loops
- [ ] Test class with 85%+ coverage covering both scenarios

## Hints
<details>
<summary>Hint 1</summary>
Use Trigger.new for before insert, and Trigger.newMap / Trigger.oldMap for after update comparison
</details>
<details>
<summary>Hint 2</summary>
Build a list of Tasks outside the loop, then do a single insert after the loop
</details>
