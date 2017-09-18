## Code Principles

### Avoid losing ideas in the code
You can leave contextual information in the code with a TODO, to inform future readers. For new feature or bugs / limitations i.e. something that should be addressed, make sure that it is noted in the issue tracker (on Github). You can use BUG for a bug, but again this should be listed in Github issue tracker. 

TODOs and BUGs shouldn’t be liberally used throughout code instead of actually addressing issues.

### Commented out code
If code is not used, then remove it. It will still be available in Git. Exceptions: Debug output not currently needed, but likely to be needed in future. Logic that was considered and developed, but is not currently needed, which might inform future development. 

Definitely remove: Long sections of dead code, long-dead code, and code that isn’t needed for normal use of the class (e.g. for some ancillary purpose now defunct).

### Readability over brevity 
E.g. no complicated one line compound statements.

### Documentation
Javadoc style is used. Every class should have at least a few lines of documentation describing its purpose and how it should be used. The same goes for method names that do anything non-trivial.

### General
**Naming:** If you can’t think of a meaningful name, it suggests the design is wrong. If you have to use a meaningless word like ‘Manager’, it means you don’t yet know what the class is doing or what it means, and need to re-design or rethink. Do not allow meaning-drift: Tight names ensure that concept A doesn’t become concept B, or some sort of A/B hybrid. See: https://en.wikipedia.org/wiki/God_object “Do not create god classes/objects in your system. Be very suspicious of an abstraction whose name contains Driver, Manager, System, or Subsystem.”

**Methods**: Method names should be descriptive (like variable names). Methods are easiest to write and maintain if they are short and single purpose. If they extend beyond one screen, think about how you can break them up into shorter units.

**Interfaces:** Code to interfaces where possible. Clear contract, allows multiple implementations and encourages separation of concerns.

**Composition over inheritance:** results in cleaner code, less coupling, easier to maintain.

**Class Construction:** setup(): Separate instantiation from initialization. There are limits to setup in constructors in Java, e.g. not safe to call member functions. So, adopt the policy of a no-arg constructor (where possible, if dependencies aren’t object lifetime) and a separate setup() method with all the parameters. See : http://stackoverflow.com/questions/5230565/can-i-call-methods-in-constructor-in-java

Instance variables are usually public. If they need to be accessed often, and would have a simple accessors, then they are left public and accessed directly. If there are internal dependencies that mean changing or nullifying an instance member would break the object or make it unstable, then make it protected and 

**Protected not Private:** We assume that people deriving objects have taken the time to understand how they work. So don’t frustrate them by making the properties Private. 

**Factories:**
Factory methods for object instantiation should be called `createXXX()` where XXX is the name of the abstract class being instantiated. This allows different factory interfaces to be implemented in the same concrete factory class. 

For example, say you have two abstract classes Abc and Def. We will then have factory interfaces for these classes:

```
interface AbcFactory {
 createAbc( type, … );
}
Interface DefFactory {
 createDef( … );
}
```

We can create a single factory class F that is able to create both abstract types, and can work out which one is being requested in each case.

```
ConcreteFactory implements AbcFactory, DefFactory {
 createAbc( type , … );
 createDef();
}
```

**Singletons:** Singleton methods to get a reference to the singleton instance are named “[SingletonName]Instance”

### Coding Style Guide
- Always use braces for “if”, even if it is a one line block
- Always use brackets to show precedence, don’t make me go and lookup the operator precedence table. Even if redundant it tells us what you intended to be the logic, which might not be what it actually does.
- Formatting. Use the formatting file (in `/resources`). In summary:
    - Java style braces: { on same line as prior statement. Not C-style: { on next line.
    - Replace tabs with spaces. 4 spaces in Java, 2 in Javascript.
    - One space on the inside of brackets (regular and angle), so that there is emphasis on the contents.
    - Compound conditionals should be set out one condition per line, as below. This allows immediate visibility of the different components, and the boolean operators between them.
        ```
        if (   ( _numIterations == -1 )
               ||  ( _iterCount < _numIterations ) ) {
            step();
        }
        ```
    - Adhere to variable naming conventions (below)
    - Example code for style:
        ```
        public class ThisIsASampleClass extends C1 implements I1, I2, I3, I4, I5 {

            public int _f1 = 1;
            private String _field2 = "";

            public void foo1( int i1, int i2, int i3, int i4, int i5, int i6, int i7 ) {
            }

            public static void longerMethod() throws Exception1, Exception2, Exception3 {
                Int i = 0;
                int[] a = new int[]{1, 2, 0x0052, 0x0053, 0x0054};
                int var1 = 1;
                foo1( 0x0051, 0x0052, 0x0053, 0x0054, 0x0055, 0x0056, 0x0057 );
                int x = ( 3 + 4 + 5 + 6 ) * ( 7 + 8 + 9 + 10 ) * ( 11 + 12 + 13 + 14 + 0xFFFFFFFF );
                assert i + j + k + l + n + m <= 2 : "assert description";
       
                super.getFoo().foo().getBar().bar();

                if( 2 < 3 ) { 
                     Return;
                }
                else if( 2 > 3 ) {
                    Return;
                }
                else {
                    Return;
                }

                for( int i = 0; i < 0xFFFFFF; i += 2 ) {
                    System.out.println(i);
                }

                while( x < 50000 ) {
                     X++;
                }

                try( MyResource r1 = getResource(); MyResource r2 = null ) {
                    doSomething();
                } 
                catch( Exception e ) {
                    processException(e);
                } 
                finally {
                    processFinally();
                }
            }

            public static void test()
                    throws Exception {
                foo.foo().bar("arg1",
                    "arg2");
                new Object() {
                };
            }

            class TestInnerClass {
            }

            interface TestInnerInterface {
            }
        }
        ```

## Variable Naming Conventions
- Do not use any abbreviations, except approved abbreviations (see table). It takes longer to look up the name of a variable in the code than to auto-complete typing it.
- Do not use incorrect pluralization.
- Give clear and descriptive names for variables and functions.
    - Don’t use very short, non standard abbreviations. They are hard for others to understand, and don’t give you information about the meaning of the variable. For example: `VeryComplicatedClassifier _vcc;`
        - Note that something like `i` in a loop is standard, and well understood, so that is fine.
    - Unless it is a descriptive name for that context, don’t use a name for a variable that is the name of the Type (or an abbreviation of the Type). It doesn’t add any information, and doesn’t describe anything about the variable. For example: `AbstractPair ap;`
- Class names start with capital letter
- Do not use Inner classes because normal classes are easier to find, especially without an IDE.
- Use camelCase for variable and function names
- All variables start with lowercase letter unless otherwise specified
- Instance member variables prefixed with “_”
- Static member variables have uppercase first letter.
- Constant variables ALL_CAPS_WITH_UNDERSCORES (e.g. public static final fields)

### Approved Abbreviations
List them here… otherwise you can’t use them!

| Abbreviation  | Expansion                                        |
| ------------- |--------------------------------------------------|
| NN            | Neural Network                                   |
| FF            | Feed Forward                                     |
| FB            | Feed Back                                        |
| U             | Unit (i.e. a value between zero and 1 inclusive) |

### Keywords

| Word (to use) | Synonyms (in place of these) | Description |
| ------------- |------------------------------|-------------|
| Seek | Jump To Move | Move the pointer in some stream to this position |
| Get/Set | | Retrieving some property or constant time calculation |
| Fetch/Persist | Store | Retrieve from/Store in long term storage |
| Find | Calc | Some computation or search required (rule of thumb linear or higher) |
| Read / Write  | 0 | File access |
| Name | See section on object naming. |
| Key |
| Suffix |

## Object Instance Naming
Instances of some Objects have names, this makes them discoverable in dictionaries (collections that allow lookup of object instances). A Name is the globally unique name of an object. Names are represented as Strings.

We apply a systematic method of generating names, to make it easy to programmatically discover the name of any given object. 

Objects have properties that can be accessed by combining the name of the object with the property name. We say that the key is the combination of the object name and the property name, the latter being a ‘suffix’ when forming the key. The Java code uses hyphens such that:

Object: KEY = NAME
Object property or member: KEY = NAME-SUFFIX

A key is composed from a Name and a Suffix. The suffix identifies a particular property of the Named object. 

Note that other objects can be part of a parent object. In this case, the child object is a property of the parent, and the same naming convention applies; name of the child object is the key of the parent’s property. In this way, trees of objects can be consistently named.

In the Database, only fully formed Keys are used. However, since many database systems use ‘key’ as a reserved word, we use ‘name’ as the storage field name.

## Exception Handling
Don’t pretend to handle something you can’t. Assuming the intended users are algorithm developers, and we are able to replay any experiment from any saved point, then there is not much advantage to continuing past an exception. In these cases it is preferable to stop immediately and allow the system to be debugged. 

Therefore the exception handling policy is to immediately stop on any exception that represents abnormal or unexpected behaviour, and let the developer look at the stack trace to try to understand what has happened. Adding more specific info before the exception is printed is helpful, though note that stderr should be used or the extra info may not be printed before the process terminates.

You should use the relevant logging package and level as defined in the logging policy, below, to print the stack trace and other info.

## Console Logging Policy
The project uses the [Apache Log4j 2](http://logging.apache.org/log4j/2.x/) logging framework. It is fast, flexible, simple and standard. Go to the website to learn about creating loggers, logging levels, architecture of the logging framework and how it can be used. We adopt the conventions described on the Log4j 2 website.

There are many ways to configure Log4j 2 logging. We use an xml configuration file, which included in the classpath (set up in the IntelliJ project, as well as in the sample run scripts). A sample basic configuration file can be found in the source code at `/resources`. 

The basic approach is to turn off all logging except for Errors, and turn on specific loggers at increasing levels of information, by exception.

Since Java does not have a preprocessor that removes logging code entirely, do not log excessively even if only in debug mode as there may be a cost even when not logging to console. Where possible, embed computation in the logging statement, so that it is not executed if that logging level is not activated. That is neater with Java 8 lambdas.

The policy on logging levels is shown below (reproduced from Wikipedia)

The following table defines the log levels and messages in log4j, in decreasing order of severity. The left column lists the log level designation in log4j and the right column provides a brief description of each log level.

| Level | Description |
| ----- |-------------|
| OFF   | The highest possible rank and is intended to turn off logging. |
| FATAL | Severe errors that cause premature termination. Expect these to be immediately visible on a status console. |
| ERROR | Other runtime errors or unexpected conditions. Expect these to be immediately visible on a status console. |
| WARN  | Use of deprecated APIs, poor use of API, 'almost' errors, other runtime situations that are undesirable or unexpected, but not necessarily "wrong". Expect these to be immediately visible on a status console. |
| INFO  | Interesting runtime events (startup/shutdown). Expect these to be immediately visible on a console, so be conservative and keep to a minimum. |
| DEBUG | Detailed information on the flow through the system. Expect these to be written to logs only. |
| TRACE | Most detailed information. Expect these to be written to logs only. Since version 1.2.12. [[ref](https://en.wikipedia.org/wiki/Log4j#cite_note-5)] |
