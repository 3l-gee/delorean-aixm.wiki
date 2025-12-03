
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