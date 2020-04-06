This page describes JSON formats for textual, permanent storage of information associated with a revision, such as the product, version, call graph, etc. Currently, three different languages are supported; C, Java, and Python.

# Table of Contents
1. [C](#c)
2. [Java](#java)
3. [Python](#python)

## C

_The following format describes C products from the Debian ecosystem._

```json
{
  "forge": "debian",
  "release": "bullseye",
  "product": "mutt",
  "version": "1.13.2-1",
  "source": "mutt",
  "architecture": "amd64",
  "generator": "cscout",
  "timestamp": "1576731656",
  "depset": [
    {
      "product": "libncursesw6",
      "forge": "debian",
      "architectures": "",
      "constraints": "[6,)",
      "dependency_type": "Depends",
      "is_virtual": false,
      "alternatives": []
    },
    {
      "product": "libc6",
      "forge": "debian",
      "architectures": "",
      "constraints": "[2.17,)",
      "dependency_type": "Depends",
      "is_virtual": true,
      "alternatives": []
    },
    {
      "product": "default-mta",
      "forge": "debian",
      "architectures": "",
      "constraints": "",
      "dependency_type": "Suggests",
      "is_virtual": true,
      "alternatives": [
        {
          "product": "mail-transport-agent",
          "forge": "debian",
          "architectures": "",
          "constraints": "",
          "dependency_type": "Suggests",
          "is_virtual": true,
          "alternatives": []
        }
      ]
    }
  ],
  "build_depset": [
    {
      "product": "zlib1g-dev",
      "forge": "debian",
      "architectures": "",
      "constraints": "",
      "dependency_type": "Build-Depends",
      "is_virtual": false,
      "alternatives": []
    }
  ],
  "undeclared_depset": [
    {
      "forge": "debian",
      "product": "libc6-dev",
      "architectures": "",
      "constraints": "",
      "dependency_type": "",
      "is_virtual": false,
      "alternatives": []
    }
  ],
  "graph": {
    "externalCalls": [
      [0, "//libc6/libc.so/C/printf()"],
      [0, "//libc6/C/libc.so/fread()"],
      [1, "//libncursesw6/libncurse.so/C/endwin()"],
      [1, "//libc6-dev//%2Fusr%2Finclude%2Fx86_64-linux-gnu%2Fsys/stat.h;S_ISREG()"]
    ],
    "internalCalls": [
      [1, 0]
    ]
  },
  "cha": {
    "binaries": {
      "mutt": {
        "/mutt/C/txt2c()": {
          "id": 0,
          "files": [
            "txt2c.c"
          ]
        },
      }
    },
    "static_functions": {
      "//./addrbook.c;RSORT()": {
        "id": 1,
        "files": [
          "addrbook.c"
        ]
      }
    }
  }
}
```
Code Fragment 1: A simple example of JSON storage for C revisions.

### Detailed description
**Forge:** The name of the forge associated with this revision.

**Release:** The name of the Debian release that includes this revision
(_Debian Specific_).

**Product:**  The name of the product associated with this revision.

**Version:** The version associated with this revision.

**Source:** The source of the related product (_Debian Specific_).

**Architecture:** The architecture associated with this revision.

**Generator:** The name of the call graph generator that created this graph.

**Timestamp:** A timestamp related to this revision, in UNIX time
(seconds from the Unix epoch).

**depset:** An array of JSON objects representing the 
[binary dependencies](https://www.debian.org/doc/debian-policy/ch-relationships.html)
of a revision. The format of a dependency object is described after this list.

**build\_depset:** An array of JSON objects representing the 
[build dependencies](https://www.debian.org/doc/debian-policy/ch-customized-programs.html#s-arch-spec)
 of a revision. The format of a dependency object is described after this list.

**undeclared\_depset:** Products related to functions found in the _Graph_
and are not included in _depset_ or _build depset_. Usually, these products
are included in 
[Debian essentials](https://www.debian.org/doc/manuals/debian-faq/pkg-basics.en.html#priority).

**Graph:** An object containing a list of internal and external calls. Each
internal call is a list of integers that represents a call using the IDs of
source and target method, both of which belong to the analyzed product.
IDs are available in the **cha**. Each external call is a list of strings.
The first string represents the ID of the source method, whereas the second
string is a Fasten URI of an external callable.

**CHA:** an object with two keys. The first one, called `"binaries"`, contains the executables and the libraries of the revision as keys, and a map containing FASTEN URIs of current revision as keys and type objects as values. A type object is composed of a key **id** (an integer), and a key **files** that is associated with a list of filenames. The second one, called `"static_functions"`, contains a map with all the static functions of the revision in FASTEN URI format as keys and type objects as values.

**Dependency objects:** Dependency objects are JSON objects that composed the depsets of a revision. This format is designed for Debian dependencies. Each object has:

* Key **product**
* Key **forge**
* Key **architecture** which consisting of a list of 
[Debian architectures](https://www.debian.org/doc/debian-policy/ch-customized-programs.html#s-arch-spec)
* Key **constraints** that contains a string with the constraint of the version for this dependency in the 
[maven format](https://docs.oracle.com/middleware/1212/core/MAVEN/maven_version.htm#CJHDEHAB)
* Key **dependency\_type** that for binary dependencies can take one of the following values; Depends, Recommends, Suggests, Enhances, Pre-Depends.
Whereas for build dependencies, one of; Build-Depends, Build-Depends-Indep, Build-Depends-Arch, Built-Using.
* Key **is\_virtual**, which takes a boolean value to declare if a dependency is 
[virtual](https://www.debian.org/doc/manuals/debian-faq/ch-pkg_basics.en.html#s-virtual) or not.
* Key **alternatives** that has associated an array of other **dependency** objects if this dependency has [alternatives](https://www.debian.org/doc/debian-policy/ch-relationships.html). 
Note that the dependency that has a list of alternatives is the highest priority alternative.

## Java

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
Code Fragment 2: A simple example of JSON storage for a JAVA revisions.


### Detailed description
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

## Python

```
{
    "product": "foo",
    "forge": "PyPI",
    "generator": "PyCG",
    "depset": [
        {"product": "a", "forge": "PyPI", "constraints": ["[1.2..1.5]","[2.3..]"},
        {"product": "b", "forge": "PyPI", "constraints": ["[2.0.1]"]}
    ],
    "version": "3.10.0.7",
    "modules": {
        "/module.name/": {
            "sourceFile": "module/name.py",
            "namespaces": {
                "0": "/module.name/",
                "1": "/module.name/Cls",
                "2": "/module.name/Cls.func()"
            }
        },
        "/other.module/": {
            "sourceFile": "other/module.py",
            "namespaces": {
                "3": "/other.module/",
                "4": "/other.module/Parent"
            }
        }
    },
    "classHierarchy": {
        "1": [4, "//external//external.package.SomeClass"],
        "4": ["//external//external.package.SomeClass"]
    },
    "graph": {
        "internalCalls": [
            [0, 1],
            [0, 2]
        ],
        "externalCalls": [
            [2, "//external//external.package.method"]
        ]
    },
    "timestamp": 123
}
```
Code Fragment 3: A simple example of JSON storage for Python revisions.

**product**: The name of the product associated with this revision.

**forge**: The name of the forge associated with this revision.

**generator**: The name of the call graph generator that created this graph.

**depset**: An array consisting of JSON objects. Each JSON object
describes a specific dependency by its *product*, *forge* and
a *constraints* list.
The latter, follows the
[maven](https://docs.oracle.com/middleware/1212/core/MAVEN/maven_version.htm#CJHDEHAB)
format for describing contraints.

**version**: The version associated with this revision.

**modules**: An object describing modules and
the namespaces defined inside them.
The internal URI formats of the module names
are used as keys while the values are objects
with the following items:
- *sourceFile*: The source file location of the
module relative to the package root.
- *namespaces*: An object with keys being
unique identifiers and values being namespaces
defined inside the module. The module's namespace
is added to this list and assigned a unique identifier,
along with the classes and functions defined inside it.
Note that function URIs are suffixed by *"()"*.

**classHierarchy**: An object describing the
[Method Resolution Order](https://www.python.org/download/releases/2.3/mro/)
of each class.
The unique integer identifiers assigned to each class in the *modules*
object are used as keys, and the values are an ordered list
decribing the MRO for that class.
The MRO list does not contain the class itself.
For internal predecessors,
the MRO items are replaced by their respective unique identifier.

**graph**: An object, containg lists of *internal*
and *external* calls.
Each call is denoted by a tuple *(source, dest)*
and describes a call from *source* to *dest*.
For internal calls, the unique integer identifiers
assigned to the source and destination
in the *modules* object are used to describe the call.
For external calls,
the unique identifier of the source is used
and the destination is an external FASTEN URI.

**timestamp**: A timestamp related to this revision,
in UNIX time (seconds from the Unix epoch).