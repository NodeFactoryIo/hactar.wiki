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

Inside root folder of project:

`go.mod` - all project dependecies are defined inside. 

`main.go` - main entry point of _hactar-daemon_.

`magefile.go` - 

`???`

#### Package structure

```
.
+-- cmd         // app
+-- internal    // private
+-- mocks       // mocks
+-- pkg         // shared
.
```

#### Tests

All test files are positioned in the same directory as a go file (set of functions) that is being tested. For example, inside `/internal/config` folder there is `config.go` and its coresponding test inside `config_test.go`. These are unit test for functions defined in go files.

```
.
+-- internal
|   +-- config
|       +-- config.go
|       +-- config_test.go
.
```

Testing itself is done using built in golang package `testing`([package documentation](https://golang.org/pkg/testing/)). Each test is represented with one function with signature `func TestXxx(*testing.T)`.

##### Naming

Test function names are constructed as follows:

**`Test`** `FunctionNameThatIsTested` _ `additionalTestDescription`

Here is example for naming test functions. It is test for function `InitMainConfig()` inside `config.go` file that checks if default values are set on init.

`TestInitMainConfig_testDefaultValues`

Getting started
----

[[/images/hactar-overview.png|ALT TEXT]]

Lotus API usage
----

CI/CD
----

Issues
----
