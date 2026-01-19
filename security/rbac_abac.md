# Authorization Models: RBAC vs ABAC vs ReBAC

"Who can do what?" - The scalability problem.

## 1. RBAC (Role-Based Access Control)
*   **Best For**: B2B SaaS, Intranets.
*   **Pattern**: User -> Role -> Permission.
*   **Hierarchical RBAC**:
    *   `Admin` inherits `Manager`.
    *   `Manager` inherits `Employee`.
*   **Database Schema**:
    *   `users_roles (user_id, role_id)`
    *   `roles_permissions (role_id, perm_id)`
*   **Python Check**:
    ```python
    @requires_permission("document:edit")
    def edit_doc(): ...
    ```

## 2. ABAC (Attribute-Based Access Control)
*   **Best For**: Complex Enterprise Rules, HIPAA/GDPR.
*   **Logic**: "Allow if User.Grade > 5 AND Resource.Confidentiality < 3 AND Time is WorkHours."
*   **Policy Engine**: Hard to implement in SQL `WHERE` clauses. Usually requires loading object into memory or using **OPA (Open Policy Agent)**.

### Example Policy (OPA Rego)
```rego
allow {
    input.user.department == input.resource.department
    input.user.clearance_level >= input.resource.classification
}
```

## 3. ReBAC (Relationship-Based Access Control)
*   **Best For**: Social Networks, Google Drive (`User A` shared folder with `User B`).
*   **Logic**: "Allow if User is an *Owner* of the Document." or "Allow if User is a *Friend* of the Owner."
*   **Google Zanzibar**: The paper that popularized this. It treats permissions as a Graph Traversal problem.
    *   `User:1` -> `member_of` -> `Group:Eng` -> `viewer_of` -> `Doc:Design`.

## 4. Comparison Summary

| Model | Complexity | Flexibility | Query Speed |
| :--- | :--- | :--- | :--- |
| **RBAC** | Low | Low (Coarse) | Fast (SQL JOIN). |
| **ABAC** | High | High (Fine) | Slow (Complex rules). |
| **ReBAC** | High | Medium | Medium (Graph traversal). |

## 5. Implementation Strategy
Start with **RBAC**. It solves 90% of problems.
Only move to ABAC/ReBAC if you have requirements like "User can only see documents they created between 9am and 5pm".
