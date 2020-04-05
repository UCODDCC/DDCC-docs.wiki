# System architecture
Let's start by exposing the system architecture and interaction

```
                                     2.resource? ___                   /‾‾‾‾‾‾‾‾‾/|
 _________               /‾‾‾‾‾‾‾‾‾‾/|---------►|  B|3:frwd: resource?/         / |
|        X|  1.request  /es.xxx.yyy/ |          |  A|---------------►|‾‾‾‾‾‾‾‾‾|  |
|‾‾‾‾‾‾‾‾‾|-----------►|‾‾‾‾‾‾‾‾‾‾|  |7:resource|L L|   6:resource   |container|  |
|>$ user  |            |regional  |  |  ip:port |O A|       ip:port  |orches-  |  /
| library | 10:response|    master|  /◄---------|A N|◄---------------|   trator| /
|_________|◄-----------|          | /           |D C|                |_________|/
                       |__________|/            |  E|                  | ▲ | | ▲
           9:response   ▲       |               |  R|                  | | | | |
      /----------------/        |                ‾‾‾                   | | | | |
      |       8:send to resource|                                      | | | | |
      |      /------------------/                 4:are you idle?      | | | | |
      |      |   /-----------------------------------------------------/ | | | |
      |      |   |     5:I am idle                                       | | | |
      |      |   |  /----------------------------------------------------/ | | |
      |      ▼   ▼  |                                                      | | |
    ________________      ________________      ________________           | | |
   /   Requested   /|    /     Used      /|    /     Used      /|          | | |
  /   resource    / |   /   resource    / |   /   resource    / |          | | |
 /      A.1      / /   /      A.2      / /   /      B.1      / /           | | |
/_______________/ /   /_______________/ /   /_______________/ /            | | |
(   container   )/    (   container   )/    (   container   )/             | | |
 ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾       ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾       ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾    DELETE     | | |
            /--------------------------------------------------------------/ | |
            |                                                                | |
            ▼                                                                | |
    ________________      ________________      Create D.1                   | |
   /    Unused     /|    /     New       /|◄---------------------------------/ |
  /   resource    / |   /   resource    / |                                    |
 /      C.1      / /   /      D.1      / /   I am Up                           |
/_______________/ /   /_______________/ /--------------------------------------/
(   container   )/    (   container   )/
 ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾       ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾
```
This diagram shows an example of fully working DDCC system where a client request an operation handled by the resource _A_, The request it shown in the steps 1-10, and additionally it is shown how the system adapts to the specific load at the moment, removing the container _C.1_ and creating a new instance of the resource _D_ in _D.1_


The system is composed of four main responsibility subsystems:

# Client library
A Easy to use client interface for initiating the request, it is not language specific, and there are some options
* _DDCC-clib_ C Library
* _DDCC-cpplib_ C++ Library (in progress)
* _DDCC-golib_ Go Package (in progress)
* _DDCC-pyddcc_ Python Library (in progress)

This Library sends request to the _DDCC-regional-master_ and receives the response, this wait is a blocking wait, so it is the user's responsibility for the parallelization of the workflow in his application.


# Regional master
The next link in the chain, responsible for requesting the resource at the _DDCC-container-orchestrator_ via the _DDCC-regional-balancer_, sending the payload to the assigned resource (container), receiving the process data from the resource and finally sending the process data back to the client.

This process is handled almost entirely by threads, one fully detached thread per client request.


# Regional balancer
A simple job, this node balances the traffic between the regional master and all the _DDCC-container-orchestrator_.
It is also responsible for accepting and configuring new _DDCC-contaier-orchestrator_ into his computing network.


# Container orchestrator and Containers
The most complex node, it handles the resources (containers) witch contains the code witch handles the client request (_Containers code_) in a specific container instantiation.

The containers are started, stopped and removed by the _Container orchestrator_, this containers can be _Docker_ containers, _Podman_ containers or any other container technology implemented.




# The Subsystems
The system is composed of multiples subsystems as shown in the diagram, the following documents explains the task and interfaces of each subsystem.

* [Libraries](Libraries)
* [Regional master](Regional-master)
* [Regional balancer](Regional-balancer)
* [Container orchestrator](Container-orchestrator)
* [Containers code](Containers-code)
* [Dockers](Dockers)

please, refer to [System overview](System-overview) for a less in depth explanation.
