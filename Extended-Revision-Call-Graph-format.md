This page describes JSON formats for textual, permanent storage of information associated with a revision, such as the product, version, call graph, etc. Currently, three different languages are supported; C, Java, and Python.

## Table of Contents
1. [C](#c)
2. [Java](#java)
3. [Python](#python)

### C

### Java

```json
{
  "product": "foo",
  "forge": "mvn",
  "generator": "bar",
  "depset": [
    [
      { "product": "a", "forge": "mvn", "constraints": ["[1.2..1.5]", "[2.3..]"] },
      { "product": "b", "forge": "mvn", "constraints": ["[2.0.1]"] }
    ]
  ],
  "version": "3.10.0.7",
  "cha": {
    "/name.space/A": {
      "methods": {
        "0": "/name.space/A.A()%2Fjava.lang%2FVoidType",
        "1": "/name.space/A.g(%2Fjava.lang%2FString)%2Fjava.lang%2FInteger"
      },
      "superInterfaces": [ "/java.lang/Serializable" ],
      "sourceFile": "filename.java",
      "superClasses": [ "/java.lang/Object" ]
    }
  },
  "graph": {
    "internalCalls": [ 
      [ 0, 1 ] 
    ],
    "externalCalls": [
      [ "1", "///their.package/TheirClass.method()Response", { "invokeinterface": "1" } ]
    ]
  },
  "timestamp": 123
}
```
Code Fragment 1: A simple example of JSON storage for revisions.


## Detailed description
**product** The name of the product associated with this revision.

**forge** The name of the forge associated with this revision.

**generator** The name of the call graph generator that created this graph.

**depset** An array, containing nested arrays of JSON objects representing a dependency set. Each nested array represents a set of dependencies within the profile in pom.xml in case profiles are present the given project. Otherwise all dependencies are put in the first nested array. Each dependency object has a key **product**, a key **forge**, and a key **constraints**. The latter has associated an array of strings representing (possibly semiopen) intervals of versions using the syntax "[.. v]" (versions up to v, inclusive), "[v ..]" (versions starting from v, inclusive), "[v .. w]" (versions from v to w, both included) or "[v]" (version v).

**version** The version associated with this revision.

**cha** A map containing a FASTEN URI of a class as a key and associated with it **Type**. Type contains the following information:
  * `"methods"` A map of methods implemented in the given class with a numerical index serving as a key and a method in schemeless canonical form as a value;
  * `"superInterfaces"`A list of super interfaces of a given class;
  * `"sourceFile"` A source file name;
  * `"superClasses"` A list of classes that this type inherits from in the order of instantiation.


**graph** An object, containing a list of **internal** and **external** calls. Each internal call is a list of integers that represents a call using the IDs of source and target method, both of which belong to the application scope. The first element of the list is the ID of the source method, and the second one is the target's ID. IDs are available in the **cha**. Each external call is a map containing a pair of elements, representing a call, as a key, and key-value metadata about the call as a value. The tuple keeps the ID of the source method in the left element and the FASTEN URI of the target method in the right element. The metadata per call is stored as a map that keys and values are Strings.

**timestamp** A timestamp associated with this revision, in UNIX time (seconds from the Unix epoch).

### Python