```mermaid
flowchart LR
    Backlog-->planned
    subgraph sprint [within Sprint]
        planned[Planned]
        review[Review]
        doing[Doing]
        planned-->doing
        doing-->review
        review-->Done
    end
```