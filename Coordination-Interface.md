# Coordination Interface
The coordination interface has only 1 action, `doUpdate( entityName )` and one event, `onUpdate( entityName )`.

The `doUpdate` action is used by client processes to trigger updates.

The `onUpdated` event is used internally to allow Nodes to detect when their children have finished updating.

## Interface Code

```
public interface Coordination {

    void doUpdate( String entityName );

    void onUpdated( String entityName );

}
```

## HTTP Interface

The HTTP interface for coordination consists of a single endpoint 'update' followed by some parameters:

1. event : Must be either 'update' or 'updated'. Calls the relevant Coordination function.

2. entity : Must be the name of an Entity in the Framework on any Node.

3. origin : Ignore for external calls, but will include the Node name if the request was generated internally.

## Example
The HTTP request below (regardless of HTTP verb) will cause an update of the entity named 'Experiment' and all its children, and childrens' children etc.

```
GET http://localhost:port/update?event=update&entity=experiment
```

