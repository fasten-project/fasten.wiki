This page summarizes the first version of the implementation and integration of the QMSTR build graphs into FASTEN's toolchain.


# Introduction

Quartermaster ([QMSTR](https://github.com/QMSTR/qmstr)), developed by project partner [Endocode AG](https://endocode.com/), is an Open Source license compliance solution that aims to establish industry standards regarding the documentation of Open Source license information across the supply chain. The command line tool integrates into the build system to learn about the software product, its sources and dependencies and then performs an analysis of the gathered information. Its goal is to reduce risk and friction in the reuse of Open Source code.
With its bidirectional connection, QMSTR has the role to detect license compliance, collecting information about the dependencies from the FASTEN call graphs, and then reporting it back to the FASTEN Knowledge Base with the license and compliance information.

The first step for this process is the generation of the concrete build graph that consists of information about all the generated artifacts that will be distributed together with the necessary source code and dependency information.

While the build graph isn’t trivial, the construction and analysis of it are vital for complex projects, enhancing the accuracy of the license and compliance analysis since the only important files for it are the ones who are actually being shipped within the package.



# Current state - Version 1

Currently, [QMSTR](https://github.com/QMSTR/qmstr) is integrated into the FASTEN toolchain as a dependency and can be called by its dedicated plug-in. For the first version of this deliverable, we concentrate on showcasing the build graph for the project Guava, written in Java.


## How to use the FASTEN's QMSTR plugin



The FASTEN QMSTR plugin is a tool to integrate the QMSTR license and compliance analysis process into FASTEN. It can be triggered by FASTEN's server and also as a standalone plugin with the following instructions:

### Arguments
- `-r` `--repo` `--repository`                Path to JSON file containing repository information
- `-c` `--credentials` `--cluster-credentials`  Path to the Kubernetes cluster credentials file

### Usage 

![Running FASTEN's QMSTR plugin](https://raw.githubusercontent.com/fullsushidev/qmstr/master/doc/static/img/qmstr-plugin.gif)

1. Start the plugin:

    ```bash
    # Example: from the FASTEN root folder
    mvn clean install exec:java \
      -f analyzer/compliance-analyzer/pom.xml \
      -Dexec.args="--repository analyzer/compliance-analyzer/dummyKafkaTopic.json \
      --cluster-credentials path/to/cluster/credentials.json"
    ```

   This demo simulates a Kafka topic consumption by reading the [`dummyKafkaTopic.json` file](dummyKafkaTopic.json).
   Upon topic consumption, the `compliance-analyzer` launches Quartermaster that will build the specified repository. 

1. Wait for the building process to be over:

    ```bash
    kubectl logs --follow \
    $(kubectl get pods --selector job-name=qmstr -o=name) qmstr-client
    ```

1. Forward two local ports to the following two ports on the DGraph's Pod:

    ```bash
    kubectl port-forward \
    $(kubectl get pods --selector job-name=qmstr -o=name) 8000:8000
    ```

    ```bash
    kubectl port-forward \
    $(kubectl get pods --selector job-name=qmstr -o=name) 8080:8080
    ```

1. Open [localhost:8000/?latest](http://localhost:8000/?latest) in your browser.

1. On Dgraph's server connection page, click on "Continue".
![Dgraph's connection page](https://raw.githubusercontent.com/fasten-project/fasten/3e9ca2e4fabe0ba621dcc2bab2ac0ff7b3662654/analyzer/compliance-analyzer/img/dgraph_login.png)

1. Navigate to the "Console" page.

1. You should now be able to query the database. Use the following query to see the build graph:
    ```graphql
    {
        # *.class files
        PackageNode(func: has(packageNodeType)) {
            uid 
            name
            version
            buildConfig
            timestamp
            packageNodeType
            targets { # a.k.a. "target FileNodes"
                uid
                path
                name
                timestamp
                fileNodeType
            }
        }

        # FileNodes of compiled outer and inner [anonymous] classes
        FileNode(func: has(fileNodeType)) {
            uid
            fileNodeType
            path
            name
            timestamp
            fileData { # points to "target FileNodes"
                uid
                fileDataNodeType
                hash
            }
            derivedFrom { # *.java files
                uid
                fileNodeType
                path
                name
                timestamp
                fileData { # outer FileData nodes
                    uid
                    fileDataNodeType
                    hash
                }
            }
        }
    }
    ```

1. The generated Build Graph should look something like this:
![Generated build graph from java guava project](https://raw.githubusercontent.com/fasten-project/fasten/3e9ca2e4fabe0ba621dcc2bab2ac0ff7b3662654/analyzer/compliance-analyzer/img/build_graph.png)



# Next steps

## C and Python build graphs:
The current code and documentation represents a first version of the build graphs and showcases one of the three programming languages that will be presented in the final version. In February 2021, build graphs from two other programming languages, namely C and python, will be added.

## Baseline of triggering build graph from fasten repo cloner:
By the end of the implementation of the build graphs, we will consume the projects' source files from FASTEN (repoCloner plugin) and trigger QMSTR jobs, the amount of successfully built build graphs generated will be analysed and further improvements will be formulated to achieve a maximum number of successful runs.