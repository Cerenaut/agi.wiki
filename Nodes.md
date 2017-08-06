The framework is implemented as a graph of Entities hosted on one or more Nodes.

Since the entire system is serialized every `update()`, there are several ways to create a Node.

# Creating an empty Node

You can create an empty Node and populate it by loading an `entity.json` and `data.json` from file.

To create an empty Node run the `main()` method in class `io.agi.framework.Main`.

This main has 1 mandatory argument and 3 optional ones. The optional arguments are differentiated by order.

arg 0 : Node `.properties` file. This contains the name, host and port for the Node. (Mandatory)

arg 1 : `entity.json` file. This contains a JSON serialization of some Entities.

arg 2 : `data.json` file. This contains a JSON serialization of some Data.

arg 3 : `config.json` file. This contains a JSON serialization of some Entity configs, allowing you to patch them without overwriting other config properties of these entities. This is useful for configuring pre-existing entities for a particular experiment.

## Example node.properties file

```
node-name=myNode
node-host=localhost
node-port=8491
coordination-type=http
persistence-type=node
```

This properties file uses Node memory for persistence - this means that all state is lost unless you export it via HTTP before the Node process ends. It uses the HTTP interface for coordination, runs on a single localhost, and uses port 8491.

## Loading Data and Entities later

Note you can also load `data.json` and `entity.json` files later, using HTTP calls. The `subtree.html` page in the UI is handy for this. If you want to do this, just skip all arguments except the `node.properties` file.

# Creating a Node and programmatically pre-populating it

Derive a class from `io.agi.framework.demo.CreateEntityMain`.

Override:

```
    public abstract void createEntities( Node n );
```

In your implementation, programmatically create some Entities which will have their own data.

For example:

```
String parentName = null;
parentName = Framework.CreateEntity( "experiment-entity", ExperimentEntity.ENTITY_TYPE, n.getName(), parentName ); 
```

The code above creates an Experiment Entity. You can also instantiate your derived classes here.

To link Entities' Data, use the SetDataReference function:

```
Framework.SetDataReference( dstName, dstSuffix, srcName, srcSuffix );
```

To set Entities' config properties, use `SetConfig`:

```
Framework.SetConfig( entityName, configPath, configValue );
```

## Complete Main class

```
public class MyDemo extends CreateEntityMain {

    public static void main( String[] args ) {
        MyDemo demo = new MyDemo();
        demo.mainImpl( args );
    }

    public void createEntities( Node n ) {
        // TODO
    }
}
```