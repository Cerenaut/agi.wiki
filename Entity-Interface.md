# Inheritance structure
## Entity case class

To create an entity, derive from io.agi.framework.Entity.

## EntityConfig base class

Entity state that is not stored as Data objects must be stored in the serializable EntityConfig of the Entity. 

To create an EntityConfig, derive a class from io.agi.framework.EntityConfig.

## Entity Factory 

When a Node is created, it requires an EntityFactory so that Entity objects can be instantiated. You will need to create a custom EntityFactory to instantiate your entities.

# Data naming

Data objects have unique names formed as ENTITY_NAME-SUFFIX. The suffixes are up to you, just make sure they're unique. Within an Entity you can access your Data using only the suffixes. From elsewhere, the full names including entity name are required.

# Abstract methods

```
public abstract void getInputAttributes( Collection< String > attributes );
```

Override getInputAttributes to add the suffixes of any input Data your Entity requires. The actual content of this data is determined later when Entities are built into a graph and Data dependencies are created. Don't try to hard-code the Data dependencies.

```
public abstract void getOutputAttributes( Collection< String > attributes, DataFlags flags );
```

Entities can create and output Data either for their own internal state, or for other Entities to use.
Add the unique String suffixes of these Data here.

```
public abstract Class getConfigClass();
```

You must provide a class for the EntityConfig of your Entity. This will be serialized as JSON and is used to hold scalar and String data associated with your Entity.

# Override methods

To actually do something in your Entity, override doUpdateSelf. The Framework will fetch all 

```
    protected void doUpdateSelf() {
        // default: Nothing.
    }
```

# Reading config

To get the state of your config object, case the member variable _config to your derived type.

# Writing config

To change the state of your config object, just modify it as any POJO. It will be persisted.

# Reading Data

To read one of your inputs, call getData( suffix )

```
Data input = getData( "an-input" );
```

You can also read your outputs this way. Optionally, you can provide a lazy default size:

```
Data output = getDataLazyResize( "an-output", DataSize.create( 10 ) );
```

# Writing Data

To persist output data, call setData:

```
setData( OUTPUT, newOutput );
```
