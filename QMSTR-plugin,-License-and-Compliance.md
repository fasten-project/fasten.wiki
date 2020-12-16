# Introduction

This page summarizes the first version of the implementation and integration of the QMSTR build graphs into FASTEN's toolchain.

### What is Quartermaster

Developed by project partner [Endocode AG](https://endocode.com), Quartermaster ([QMSTR](https://github.com/QMSTR/qmstr)) is an Open Source license compliance solution that aims to establish industry standards regarding the documentation of Open Source license information across the supply chain.
The command-line tool integrates into the build system to learn about the software product, its sources, and dependencies and then performs an analysis of the gathered information.
Its goal is to reduce risk and friction in the reuse of Open Source code.
With its bidirectional connection, QMSTR has the role to detect license compliance, collecting information about the dependencies from the FASTEN call graphs, and then reporting it back to the FASTEN Knowledge Base with the license and compliance information.

The first step for this process is the generation of the concrete build graph that consists of information about all the generated artifacts that will be distributed together with the necessary source code and dependency information.

While the build graph isn’t trivial, the construction and analysis of it are vital for complex projects, enhancing the accuracy of the license and compliance analysis since the only important files for it are the ones that are being shipped within the package.

# QMSTR before the integration with FASTEN

QMSTR was born as a command-line tool to be launched locally.\
This, however, did not align with the ultimate purpose of integrating FASTEN in CI/CD pipelines (§§ 4.1 4.3.2, D6.3).

# QMSTR/FASTEN integration: first version (build graph)

QMSTR has been integrated into FASTEN's toolchain as a dependency and can be launched through its dedicated plugin.\
For the first version of D4.1, we concentrate on showcasing the build graph of any Maven project.

To make this integration happen, QMSTR moved to the cloud: the build graph is being built in the cloud while building the Maven project.
All these tasks are being performed by different containers.
A fully-distributed multi-pod architecture is currently under development.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/fasten-project/fasten/img/qmstr/sequence_diagram.png" width="75%">
</p>

The FASTEN QMSTR plugin is triggered by the FASTEN server; however, it can also be launched as a standalone plugin for debugging purposes ([step-by-step guide](https://github.com/fasten-project/fasten/blob/endocode/compliancePlugin/analyzer/compliance-analyzer/README.md), [video](https://youtu.be/N3qAcCOHz2w)).

<p align="center">
    <img src="https://raw.githubusercontent.com/fullsushidev/qmstr/master/doc/static/img/qmstr-plugin.gif">
</p>

# QMSTR/FASTEN integration: [second version](https://github.com/fasten-project/fasten/pull/78) (analysis)

The License and Compliance plugin now also analyzes Maven projects using [scancode](https://github.com/nexB/scancode-toolkit).\
As a result of this phase, our graph database is augmented with license and compliance information.

<p align="center">
        <img src="https://raw.githubusercontent.com/wiki/fasten-project/fasten/img/qmstr/build_graph.png" alt="Generated Build Graph example"/>
</p>

The left part of the graph consists of the usual build graph, having, in this case, a single (Java) package node in green as the central node. License and compliance information is on the right, having the analyzer node in pink right in the middle.

This was part of deliverable 4.2 "_Detection of license obligations and metadata and application to the call graphs_".

# QMSTR/FASTEN integration: [third version](https://github.com/fasten-project/fasten/pull/48) (report)

As a result of the [analysis phase](#qmstrfasten-integration-second-version-analysis),
the License and Compliance plugin produces
a Kafka message
having
[this format](https://github.com/fasten-project/fasten/wiki/Kafka-Topics#fastenqmstr).
\
More specifically,
a custom QMSTR reporter
interrogates the internal graph database
to fetch license information,
formats the result into a message
having the previous format,
and sends it back to Kafka.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/fasten-project/fasten/img/qmstr/sequence_diagram2.png" width="75%">
</p>

This was part of the deliverable
4.3
"_D4.3 Implementation of a license compliance and compatibility solver operating on the call graphs - Version 1_".

## Technical details

QMSTR is a modular application
composed of three main phases:
build,
analysis,
and
report.

To achieve this task,
we developed a
[custom reporter](https://github.com/endocode/qmstr/tree/fasten-reporter-standalone/modules/reporters/fasten-reporter-standalone)
(phase 3 module)
to fetch data of interest
and
format it accordingly to
[this format](https://github.com/fasten-project/fasten/wiki/Kafka-Topics#fastenqmstr).
More specifically,
this version returns
licenses
and
SHA-1 hashes
of
`*.java`
and
`*.class`
files.

So far,
QMSTR has been using
classic
[gRPC](https://grpc.io/)
calls
to orchestrate its different modules,
but to achieve better
maintainability,
robustness,
and
(horizontal) scalability,
it is progressively moving towards
a message broker-based solution.
The
custom reporter
waits for a
[RabbitMQ](https://www.rabbitmq.com)
message
before starting its execution:
this will make sure that reporting
starts once the build and analysis phase are over.

# Next steps

### MVP: remaining phases

The analysis and reporting phases are currently being moved to the cloud so that QMSTR can run to completion.

- [x] The analysis phase utilizes a range of tools to augment the knowledge graph with metadata about the software for example by executing static analysis tools or retrieving information from other data sources. By combining the build graph with the results of the analysis phase, QMSTR can determine accurately what license and authorship metadata is relevant for the package that is finally distributed. It is also able to identify which elements of the source code are tests, examples, or other fragments that do not get distributed and do not affect the license and authorship of the distributed package.

    - [ ] Integrate License and Compliance information into FASTEN's Knowledge Base.

- [x] The reporting phase formats the results in the knowledge graph for a specific need. Creating a package SPDX manifest is done by using a reporter, as is triggering notification or producing CI test results. During the reporting phase, no additional data may be added to the knowledge graph anymore. It is considered frozen.

### C and Python build graphs

The current code and documentation represents a first version of the build graphs and showcases one of the three programming languages that will be presented in the final version.
In February 2021, build graphs from two other programming languages, namely C and python, will be added.
