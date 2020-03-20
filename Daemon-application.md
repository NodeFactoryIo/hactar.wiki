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

`go.mod` - all project dependecies are defined inside. 

`main.go` - main entry point of _hactar-daemon_. Set up cli commands and initialize _configuration_ and _session_.

`magefile.go` - used as replacement for make file (_build binaries, run linter + test together_). For more details see [magefile documentation](https://magefile.org/)

#### Root package structure

```
.
+-- cmd         // cli setup, individual cli command implementation
+-- internal    // project specific code, most logic is implemented here
+-- mocks       // stores generated mocks
+-- pkg         // shared code: logger setup and util functions
.
```

`TODO` link detailed explanation to choosing this package structure

#### Configuration

Project configuration is expected as yaml file. Depending on ENV enviroment variable, expected configuration file name is: `config-ENV.yaml`. For example, if program is started with: `ENV=test hactar-daemon start` than expected configuration file name is `config-test.yaml`

#### Code structure

As hactar-daemon is cli application it supports multiple commands that can be invoked. The most important one is `start`. It starts monitoring processes trough `LotusClient` and reporting trough `HactarClient`. The basic flow and components communication is shown in the picture below.

[[/images/hactar-overview.png|ALT TEXT]]

The entry point of the whole application is `main.go` file. Here **configuration is loaded from file** (or set to default values), **session object is loaded from file** (`TODO`see for mode details) and **cli setup is done**.

Implementations of specific cli commands are found inside `cmd/hactar` package. These commands are implemented using an external library for building command-line interfaces ([lib documentation](github.com/mkideal/cli)).

Start commands creates multiple tickers ([time.Ticker](https://golang.org/pkg/time/#Ticker)) that invoke stat collecting functions on set intervals. Additionally instances of `HactarClient` and `LotusClient` are created here and passed to ticker initialization functions (see code snip below).

``` go
stats.StartMonitoringStats(hactarClient, lotusClient)
stats.StartMonitoringBlocks(hactarClient, lotusClient, currentSession)
stats.StartMonitoringNodeUptime(hactarClient, lotusClient, currentSession)
stats.StartMonitoringBalance(hactarClient, lotusClient, currentSession)
```

Inside `stats` package there are multiple groups of stat collecting functions. For example, inside `balance.go` file there are 2 functions. `StartMonitoringBalance` that starts new `Ticker` on specific interval defined in configuration as `stats.balance.interval` and `SubmitNewBalanceReport` that collects balance information and reports it to backend. This pattern of one _initialization_  and one _stat reporting_ function is used for all different stat groups that are being collected (_each stat group has different interval in configuration_).

Getting started
----

#### Running application

#### Expanding lotus client

#### Expanding hactar client

#### Expanding stats monitoring

#### Adding new commands

#### Expanding status object

#### Mocks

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

Lotus API usage
----
`TODO`

CI/CD
----
`TODO`

Issues
----

`TODO`magefile cleanup, better setup

`TODO`configuration