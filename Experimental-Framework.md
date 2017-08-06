# About the Experimental Framework

The Experimental Framework (AGIEF) is a distributed system to allow high performance parallel implementation of algorithms across multiple computers. 

It is intended to be device agnostic because processing nodes can run CPU or GPU computation, in any language as long as they respect the HTTP control and data I/O interfaces.

We provide implementations in Java for most of our algorithms and core framework components.

Data must be persisted in the Persistence Layer (in-memory, JSON files or JDBC (e.g. Postgres)) so that experiments can be paused, serialized and resumed. This also allows results to be saved and analysed later.

Since the state of the system is serializable, we can retrospectively develop tools to debug the state of the system.

The system architecture is shown below.

![](https://github.com/ProjectAGI/agi/blob/master/doc/diagrams/AGIEF%20v3.0%20-%20System%20Architecture%20-%20conceptual.png)

# Concept

The framework is a distributed system comprising several Processes. Inter-process communication is via HTTP.

* At least one [Coordinator](Coordination-Interface) process (default implementation: Java)
* Zero or more compute Nodes that manipulate data
* Zero or more Client interfaces to observe and control the system (typically, a web browser)

The Client process interacts with the Coordinator process to trigger processing by Nodes. All state is stored in the persistence layer between updates. 

## [Nodes](Nodes)

* The framework supports a distributed graph of Compute Nodes

* The entire framework code can be executed on a single Node in a single local computer in an IDE debugger, or on a network of Nodes in remote cloud instances.

* We currently use Java for compute nodes, but this isn't essential; Nodes can be implemented in a mix of languages.

* Each Compute Node has any number of Entity nodes (Entity class), which can own Data (Data class). A Data is an N-dimensional matrix (aka Buffer, or Tensor, in some circles) of real values.

* Each Node is responsible for Persistence of its local Entities.

## [Entities](Entity-Interface)

* Entities are the conceptual building blocks of the framework. All computation is done within a single Entity. 

* Similar to a Lambda, Entities have a single `update()` method. This method is intended to update the state of the entity. 

* Entities have zero or one parents and zero or more child entities. An update to an Entity causes its children to be updated also.

* An Experiment is a root entity without a parent, and with its descendants is therefore a self-contained subtree. Experiments are independent (a framework can support multiple experiments simultaneously).

* This framework allows parallel and consecutive dependencies between Entities to be described (siblings are parallel, children are sequential).

* Algorithms are updated iteratively via the `update()` call. Between iterations, all data is persisted, therefore components are otherwise stateless and reproducible, repeatable, visualisable. Apart from Data interfaces, the only function you can perform on nodes is `update()`.

## [Coordination](Coordination-Interface)

* When an Entity is updated, it triggers an update of all its children. 

* For synchronization, an "updated" event is sent when an entity has finished updating. The update time includes the update of all children. The updated event will not be sent until all children of the Entity have updated (including grandchildren, etc.) and all results have been persisted.

## Serialization and Persistence

* We use JSON format for remote serialization, which is slow, but web friendly for debugging / understanding

* Within a Node we use JDBC (SQL), JSON file, and lazy in-memory implementations of a persistence layer. The latter is much faster.

## Visualization and Debugging

* We provide a HTTP & HTML user interface to explore and visualize the state of the algorithms.

