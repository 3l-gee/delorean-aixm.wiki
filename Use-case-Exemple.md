
```mermaid
---
title: AIXM In
---
sequenceDiagram
    participant xml@{ "type" : "collections" }
    participant delorean@{ "type" : "control" }
    participant psql@{ "type" : "database" }
    participant layer@{ "type" : "collections" }
    xml->>delorean:marshall
    delorean->>psql:persiste
    psql->>layer:compute

```

```mermaid
---
title: AIXM out
---
sequenceDiagram
    participant xml@{ "type" : "collections" }
    participant delorean@{ "type" : "control" }
    participant psql@{ "type" : "database" }
    participant layer@{ "type" : "collections" }
    psql->>delorean:extract
    delorean->>xml:unmarshall
```

```mermaid
---
title: AIXM in merge
---
sequenceDiagram
    participant xml@{ "type" : "collections" }
    participant delorean@{ "type" : "control" }
    participant psql@{ "type" : "database" }
    participant layer@{ "type" : "collections" }
    xml->>delorean:marshall
    psql->>delorean:extract
    delorean->>delorean:merge
    delorean->>psql:persiste
    delorean->>psql:update
    psql->>layer:compute
```

```mermaid
---
title: AIXM update
---
sequenceDiagram
    participant xml@{ "type" : "collections" }
    participant delorean@{ "type" : "control" }
    participant psql@{ "type" : "database" }
    participant layer@{ "type" : "collections" }
    layer->>psql:edit
    psql->>psql:trigger fc
    psql->>psql:stored prc
    psql->>layer:compute
```


```mermaid
---
title: Timeslices Update process
---
flowchart TD
    A[timeslice::approved] ==>|update| C[timeslice::pending]
    C ==> F(edit)
    F ==> C
    C ==> |aproved| E[timeslice::approved]
    A-.-> AA[(update trigger)]
    AA -.-> C
    C -.-> AB[(approve trigger)]
    AB -.-> E
```

```mermaid
---
title: Timeslices Correct process
---
flowchart TD
    A[timeslice::approved] ==>|correct| C[timeslice::pending]
    C ==> F(edit)
    F ==> C
    C ==> |aproved| E[timeslice::approved]
    A-.-> AA[(Correct trigger)]
    AA -.-> C
    C -.-> AB[(approve trigger)]
    AB -.-> E
```