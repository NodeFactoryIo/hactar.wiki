> Documentation on Go daemon application

Daemon application for Hactar is used for reporting data related to miner performance. This is done by querying lotus node and miner. Complete code can be found in [hactar-daemon repository](https://github.com/NodeFactoryIo/hactar-daemon).

##### Contents  

[Overview](#overview)  
[Getting started](#getting-started)
[Lotus API usage](#lotus-api)
[CI/CD](#ci-cd)
[Issues](#issues)

Overview
----

### Main code structure

All test files are positioned in the same directory as a go file (set of functions) that is being tested. For example, inside `/internal/config` folder there is `config.go`

[[/images/test-hierarchy.png|ALT TEXT]]

Getting started
----

Lotus API usage
----

CI/CD
----

Issues
----
