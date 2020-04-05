The system is composed of four main responsibility subsystems:

# Client library
A Easy to use client interface for initiating the request, it is not language specific, and there are some options
* _DDCC-clib_ C Library
* _DDCC-cpplib_ C++ Library (in progress)
* _DDCC-golib_ Go Package (in progress)
* _DDCC-pyddcc_ Python Library (in progress)

This Library sends request to the _DDCC-regional-master_ and receives the response, this wait is a blocking wait, so it is the user's responsibility for the parallelization of the workflow in his application.


# DDCC-regional-master
The next link in the chain, responsible for requesting the resource at the _DDCC-container-orchestrator_ via the _DDCC-regional-balancer_, sending the payload to the assigned resource (container), receiving the process data from the resource and finally sending the process data back to the client.

This process is handled almost entirely by threads, one fully detached thread per client request.


# DDCC-regional-balancer
A simple job, this node balances the traffic between the regional master and all the _DDCC-container-orchestrator_.
It is also responsible for accepting and configuring new _DDCC-contaier-orchestrator_ into his computing network.


# DDCC-container-orchestrator
The most complex node, it handles the resources (containers) witch contains the code witch handles the client request (_DDCC-containers-code_) in a specific container instantiation.

The containers are started, stopped and removed by the _DDCC-container-orchestrator_, this containers can be _Docker_ containers, _Podman_ containers or any other container technology implemented.

***
Please, refer to [Developer](Developer#subsystems) for an in depth explanation
