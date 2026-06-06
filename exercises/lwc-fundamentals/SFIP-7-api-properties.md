# SFIP-7 — [LWC-F1] Component structure and @api properties
**Epic:** LWC Fundamentals | **Difficulty:** Medium | **Time limit:** 20 min

## Problem
Build a `productCard` LWC component that accepts `name`, `price`, and `description`
as public properties and displays them in a formatted SLDS card.

## Acceptance Criteria
- [ ] Uses `@api` for all three properties
- [ ] Shows `"Price not available"` if price is not provided
- [ ] Styled with SLDS utility classes (no inline styles)
- [ ] No child components required

## Hints (read only if stuck for more than 5 minutes)
<details>
<summary>Hint 1</summary>
@api properties are declared in the JS file and bound in the HTML with {propertyName}
</details>
<details>
<summary>Hint 2</summary>
Use a getter to return the default price string when price is undefined or null
</details>
