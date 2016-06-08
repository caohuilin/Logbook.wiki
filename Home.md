# Workflow

---

## Specific Flow

1. Product manager proposes a new issue according to the business requirement in core-platform.
2. Engineer selects a right repository and proposes an issue based on the business issue.
3. A new Engineering issue and the corresponding business issue should be accomplished.
4. Engineer develops in the repository that he or she selected previously.

## Chart
```flow
st=>start: Start
op1=>operation: Propose a new business Issue.
op2=>operation: Select a right repository.
op3=>operation: Propose a new engineering Issue.
op4=>operation: Develop in selected repository.
e=>end

st->op1->op2->op3->op4->e
```