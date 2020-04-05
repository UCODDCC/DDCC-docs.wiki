# System architecture
Let's start by exposing the system architecture and interaction

```
                                     2.resource? ___                   /‾‾‾‾‾‾‾‾‾/|                   
 _________               /‾‾‾‾‾‾‾‾‾‾/|---------►|  B|frwd: request?   /         / |
|        X|  1.request  /es.xxx.yyy/ |          |  A|---------------►|‾‾‾‾‾‾‾‾‾|  |
|‾‾‾‾‾‾‾‾‾|-----------►|‾‾‾‾‾‾‾‾‾‾|  | resource |L L|                |orches-  |  /      I am up
|>$ user  |            |regional  |  |  ip:port |O A|resource ip:port|   trator| / ◄-------------------
| library |  response  |    master|  /◄---------|L N|◄---------------|_________|/                     |
|_________|◄-----------|          | /           |D C|                 |   ▲ | \    create D.1         |
                       |__________|/            |  E|                 |   | |  ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾|    |
                                                |  R|                 |   |  \                   |    |
                                                 ‾‾‾   are you idle?  |   |   \D                 |    |
         |‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾   |   |E                 |    |
         |                                                                |   |L                 |    |
         |      I am idle                                                 |   |E                 |    |
         |   |‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾   |T                 |    |
         |   |                                                                |E                 |    |
         ▼   |                                                                ▼                  ▼    |
    ________________      ________________      ________________      ________________      ________________        
   /   Requested   /|    /     Used      /|    /     Used      /|    /    Unused     /|    /     New       /|
  /   resource    / |   /   resource    / |   /   resource    / |   /   resource    / |   /   resource    / |
 /      A.1      / /   /      A.2      / /   /      B.1      / /   /      C.1      / /   /      D.1      / /
/_______________/ /   /_______________/ /   /_______________/ /   /_______________/ /   /_______________/ /
(   container   )/    (   container   )/    (   container   )/    (   container   )/    (   container   )/
 ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾       ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾       ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾       ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾       ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾
```


