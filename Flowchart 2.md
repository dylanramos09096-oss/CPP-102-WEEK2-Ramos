```mermaid
flowchart TD
A([Start])--> B[/Input grade/]
B--> C{Is grade >= 60?}
C-->Yes-->D[/Display Passed/]
C-->No-->E[/Displas Failed/]
D-->F([End])
E-->F
```