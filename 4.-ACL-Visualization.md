### Path Selection Logic for ACL Graphs

When constructing the ACL graph, Neo4LDAP employs a path selection algorithm designed to extract the most relevant privilege escalation paths. This is essential not only for improving graph clarity, but also to meet a fundamental structural requirement: maintaining a **Directed Acyclic Graph (DAG)**.

Rendering all possible paths would quickly lead to an unreadable graph and introduce cycles.

---

### Path Selection Strategy

Neo4LDAP uses a scoring system based on weighted ACL types to determine the most appropriate paths to retain in the final graph. These weights and the comparison logic are defined in the `N4L_ACLs.py` file.

> ⚠️ **Warning:** It is strongly recommended **not to modify these weight values**, as large differences between them may destabilize the algorithm's behavior. If adjustments are necessary, keep weights within a range of **1 to 5**.

Additionally, **if a node has multiple ACLs pointing to the same target node**, only the ACL with the **highest assigned weight** is considered for path evaluation. This avoids redundancy and helps maintain consistent scoring logic.


---

### Path Comparison Criteria

The algorithm selects the "best" path between two or more candidates according to the following logic:

1. **Higher average ACL weight** is preferred  
2. If equal, the path with the **fewer total ACLs** is preferred  
3. If still equal, the path with the **higher minimum ACL weight** is preferred

This tiered approach ensures the selected paths are both meaningful and minimal, balancing privilege depth with graph simplicity.
