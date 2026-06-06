# SFIP-12 — [LWC-A1] Parent–child communication with custom events
**Epic:** LWC Advanced | **Difficulty:** Medium | **Time limit:** 30 min

## Problem
Build a parent component with a child list component.
Clicking an item in the child fires a custom event.
The parent listens and displays the selected item's details.

## Acceptance Criteria
- [ ] Child component renders a list of items (hardcoded array is fine)
- [ ] Clicking an item dispatches a custom event with the item data in `detail`
- [ ] Parent listens with `on<eventname>` in the HTML template
- [ ] Parent displays the selected item's name and description
- [ ] No direct DOM manipulation — no `querySelector` for data passing

## Hints
<details>
<summary>Hint 1</summary>
Use: this.dispatchEvent(new CustomEvent('itemselect', { detail: item }))
</details>
<details>
<summary>Hint 2</summary>
In the parent HTML: <c-child-list onitemselect={handleItemSelect}></c-child-list>
</details>
