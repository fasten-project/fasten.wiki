# Introduction

This page summarizes the first version of the implementation and integration of the QMSTR build graphs into FASTEN's toolchain.

### What is Quartermaster

Developed by project partner [Endocode AG](https://endocode.com), Quartermaster ([QMSTR](https://github.com/QMSTR/qmstr)) is an Open Source license compliance solution that aims to establish industry standards regarding the documentation of Open Source license information across the supply chain.
The command-line tool integrates into the build system to learn about the software product, its sources, and dependencies and then performs an analysis of the gathered information.
Its goal is to reduce risk and friction in the reuse of Open Source code.
With its bidirectional connection, QMSTR has the role to detect license compliance, collecting information about the dependencies from the FASTEN call graphs, and then reporting it back to the FASTEN Knowledge Base with the license and compliance information.

The first step for this process is the generation of the concrete build graph that consists of information about all the generated artifacts that will be distributed together with the necessary source code and dependency information.

While the build graph isn’t trivial, the construction and analysis of it are vital for complex projects, enhancing the accuracy of the license and compliance analysis since the only important files for it are the ones who are being shipped within the package.

# QMSTR before the integration with FASTEN

QMSTR was born as a command-line tool to be launched locally.\
This, however, did not align with the ultimate purpose of integrating FASTEN in CI/CD pipelines (§§ 4.1 4.3.2, D6.3).

# QMSTR/FASTEN integration: first version

QMSTR has been integrated into FASTEN's toolchain as a dependency and can be launched through its dedicated plugin.\
For the first version of D4.1, we concentrate on showcasing the build graph of any Maven project.

To make this integration happen, QMSTR moved to the cloud: the build graph is being built in the cloud while building the Maven project.
All these tasks are being performed by different containers.
A fully-distributed multi-pod architecture is currently under development.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/fasten-project/fasten/img/qmstr_cloud_v1.png" width="75%">
</p>

The FASTEN QMSTR plugin is triggered by the FASTEN server; however, it can also be launched as a standalone plugin for debugging purposes ([step-by-step guide](https://github.com/fasten-project/fasten/blob/endocode/compliancePlugin/analyzer/compliance-analyzer/README.md), [video](https://youtu.be/N3qAcCOHz2w)).

<p align="center">
    <img src="https://raw.githubusercontent.com/fullsushidev/qmstr/master/doc/static/img/qmstr-plugin.gif">
</p>

# Next steps

### MVP: remaining phases

The analysis and reporting phases are currently being moved to the cloud so that QMSTR can run to completion.

- The analysis phase utilizes a range of tools to augment the knowledge graph with metadata about the software for example by executing static analysis tools or retrieving information from other data sources. By combining the build graph with the results of the analysis phase, QMSTR can determine accurately what license and authorship metadata is relevant for the package that is finally distributed. It is also able to identify which elements of the source code are tests, examples, or other fragments that do not get distributed and do not affect license and authorship of the distributed package.

- The reporting phase formats the results in the knowledge graph for a specific need. Creating a package SPDX manifest is done by using a reporter, as is triggering notification or producing CI test results. During the reporting phase, no additional data may be added to the knowledge graph anymore. It is considered frozen.

### C and Python build graphs

The current code and documentation represents a first version of the build graphs and showcases one of the three programming languages that will be presented in the final version.
In February 2021, build graphs from two other programming languages, namely C and python, will be added.
