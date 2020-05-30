# Repository Architecture Diagrams

## repo.ius.io

```
            +-------------+
            | CDN service |
            +-------------+
                   |
                   |
           +----------------+
           | load balancers |
           +----------------+
               |        |
               |        |
+----------------+    +----------------+
| origin1 server |    | origin2 server |
+----------------+    +----------------+
```

## vault.ius.io

```
   +-------------+
   | CDN service |
   +-------------+
          |    
          |    
+--------------------+
| cloud files bucket |
+--------------------+
```