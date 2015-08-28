# About the Experimental Framework

The Experimental Framework (AGI-EF) is a distributed system to allow high performance parallel implementation of algorithms across multiple computers. 

It is intended to be device agnostic because processing nodes can run CPU or GPU computation, in any language as long as they respect the HTTP control and data I/O interfaces.

We provide implementations in Java for most of our algorithms and core framework components.

Data must be persisted in the database via the HTTP API so that experiments can be paused, serialized and resumed. This also allows results to be saved and analysed later.

Since the state of the system is serializable, we can retrospectively develop tools to debug the state of the system.

# Core components

The framework is a distributed system comprising several Processes. Inter-process communication is via HTTP.

* At least one Coordinator process (default implementation: Java)
* One Database with a RESTFUL HTTP API
* Zero or more Nodes that manipulate data
* Zero or more Client interfaces to observe and control the system (typically, a web browser)

The Client process interacts with the Coordinator process to trigger processing by Nodes. All state is stored in the Database. 

# Installation instructions

Can be found in the [[Experimental Framework Install]] page.

