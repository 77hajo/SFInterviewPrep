# SFIP-9 — [LWC-F3] Wire service — display Account record
**Epic:** LWC Fundamentals | **Difficulty:** Medium | **Time limit:** 25 min

## Problem
Build a component that takes a `recordId` via `@api` and uses the wire service
to display the Account **Name**, **Phone**, and **Industry** fields.

## Acceptance Criteria
- [ ] Uses `@wire` with `getRecord` from `lightning/uiRecordApi`
- [ ] Imports the three field references correctly (not hardcoded strings)
- [ ] Shows a spinner while data is loading
- [ ] Shows an error message if the wire call fails
- [ ] Displays the three fields when loaded

## Hints
<details>
<summary>Hint 1</summary>
Import fields as: import NAME_FIELD from '@salesforce/schema/Account.Name'
</details>
<details>
<summary>Hint 2</summary>
Use getFieldValue(this.account.data, NAME_FIELD) to extract values
</details>
