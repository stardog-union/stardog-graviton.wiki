This page dumps the output of `stardog-graviton`'s command line help. It may be stale.

### `stardog-graviton help`
```
usage: stardog-graviton [<flags>] <command> [<args> ...]

The stardog virtual appliance manager.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [ERROR | DEBUG | INFO | WARN]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output

Commands:
  help [<command>...]
    Show help.

  launch [<flags>] <name>
    Walk through a launch from scratch.

  destroy [<flags>] <name>
    Destroy everything associated with a deployment.

  status [<flags>] <deployment name>
    Check the status of a full deployment.

  logs [<flags>] <deployment name>
    Gather the logs of all the Stardog nodes.

  leaks [<flags>]
    Check aws services for possible resource leaks.

  ssh <deployment>
    ssh into the bastion node.

  about
    Display information about this program.

  baseami [<flags>] <release> <sd-version>
    Create a base ami.

  deployment new [<flags>] <name> <sd-version>
    Define a new deployment but do not create volumes or launch an instance.

  deployment destroy [<flags>] <deployment>
    Destroy the deployment. This will fail if volumes exist or an instance is running.

  deployment list
    List the knwon deployments.

  volume new <deployment> <license> <size> <count>
    Create new backing storage.

  volume destroy [<flags>] <deployment>
    This will destroy the volumes permanently.

  volume status <deployment>
    Display information about the volumes.

  instance new [<flags>] <deployment> <zk>
    Create new set of VMs running Stardog.

  instance destroy [<flags>] <deployment>
    Destroy the instance.

  instance status <deployment>
    Get information about the instance.
```

### `stardog-graviton help launch`
```
usage: stardog-graviton launch [<flags>] <name>

Walk through a launch from scratch.

Flags:
  --help                         Show context-sensitive help (also try --help-long and --help-man).
  --version                      Show application version.
  --console-file=CONSOLE-FILE    Instead of sending console output to stdout send it here
  --log-level="INFO"             Log level [ERROR | DEBUG | INFO | WARN]
  --config-dir="/Users/<user>/.graviton"
                                 The path for the log file
  --verbose ...                  How much output to send to the console
  --quiet                        Minimal console output
  --interactive                  Ask all questions even if there are default values.
  --force                        Do not ask questions.
  --type="aws"                   The type of cloud with which graviton will interact (only aws supported).
  --name=NAME                    The name of the deployment. It must be unique to this account.
  --sd-version=""                The stardog version to associate with this deployment.
  --private-key=""               The path to the private key
  --license=""                   Path to your stardog license.
  --release=""                   Path to the stardog release zip file.
  --volume-size=10               The size of each storage volume in gigabytes.
  --root-volume-size=16          The size of each stardog node root volume in gigabytes.
  --node-count=3                 The number storage volume. This will be the size of the stardog cluster
  --zk-count=3                   The number of zookeeper nodes.
  --stardog-properties=""        A custom stardog properties file.
  --custom-log4j=CUSTOM-LOG4J    A custom log4j file.
  --no-wait                      Block until the stardog instance is healthy.
  --wait-timeout=600             The number of seconds to block waiting for the stardog instance to become healthy.
  --connection-timeout=300       The maximum number of seconds that a connection to Stardog can be idle.
  --env=ENV ...                  Set an environment variable before running Stardog. The format should be key=value. This option can be used multiple times. Advanced feature.
  --cidr="<mask>"                The network mask to which stardog access will be limited. The default is the IP of this machine.
  --memory="2g"                  The amount of memory to give the JVM that runs Stardog nodes. This will set the maximum amount of memory, the starting amount of memory, and the direct memory to
                                 this value.
  --memory-direct=MEMORY-DIRECT  The amount of direct memory to give the JVM that runs Stardog nodes.
  --memory-max=MEMORY-MAX        The maximum amount of memory to give the JVM that runs Stardog nodes.
  --memory-start=MEMORY-START    The starting amount of memory to give the JVM that runs Stardog nodes.
  --disable-security             Run the Stardog servers without security.
  --custom-exec=CUSTOM-EXEC      A custom script to run on Stardog nodes (experimental).
  --custom-zk-exec=CUSTOM-ZK-EXEC
                                 A custom script to run on Zookeeper nodes (experimental).
  --region="us-west-1"           The aws region to use [us-west-1 | us-west-2 | us-east-1 | us-east-2 | eu-central-1 | eu-west-1]
  --zk-instance-type="t2.small"  The instance type to use for zookeeper VMs
  --sd-instance-type="t2.medium"
                                 The instance type to use for stardog VMs
  --aws-key-name=""              The AWS ssh key name.

Args:
  <name>  The name of the deployment. It must be unique to this account.
```

### `stardog-graviton help destroy`
```
usage: stardog-graviton destroy [<flags>] <name>

Destroy everything associated with a deployment.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [WARN | ERROR | DEBUG | INFO]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output
  --force                      Do not verify with the destruction.

Args:
  <name>  The name of the deployment to destroy.
```

### `stardog-graviton help status`
```
usage: stardog-graviton status [<flags>] <deployment name>

Check the status of a full deployment.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [ERROR | DEBUG | INFO | WARN]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output
  --json-file=JSON-FILE        The path to the json output file.
  --internal-health            Do not verify with the destruction.

Args:
  <deployment name>  The name of the deployment to inspect.
```

### `stardog-graviton help logs`
```
usage: stardog-graviton logs [<flags>] <deployment name>

Gather the logs of all the Stardog nodes.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [DEBUG | INFO | WARN | ERROR]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output
  --output-file=OUTPUT-FILE    The path to the output file.

Args:
  <deployment name>  The name of the deployment to inspect.
```

### `stardog-gravition help leaks`
```
usage: stardog-graviton leaks [<flags>]

Check aws services for possible resource leaks.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [ERROR | DEBUG | INFO | WARN]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output
  --destroy                    Destroy any of the resources found.
  --force                      Destroy any of the resources found without first asking.
  --deployment-name=DEPLOYMENT-NAME
                               Limit the search to a particular deployment name.
  --region="us-west-1"         The aws region to use [us-west-1 | us-west-2 | us-east-1 | us-east-2 | eu-central-1 | eu-west-1]
```

### `stardog-graviton help baseami`
```
usage: stardog-graviton baseami [<flags>] <release> <sd-version>

Create a base ami.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [DEBUG | INFO | WARN | ERROR]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output
  --region="us-west-1"         The aws region to use [us-west-1 | us-west-2 | us-east-1 | us-east-2 | eu-central-1 | eu-west-1].

Args:
  <release>     The stardog release file.
  <sd-version>  The stardog release version to will be baked into this file.
```

### `stardog-graviton help deployment new`
```
usage: stardog-graviton deployment new [<flags>] <name> <sd-version>

Define a new deployment but do not create volumes or launch an instance.

Flags:
  --help                         Show context-sensitive help (also try --help-long and --help-man).
  --version                      Show application version.
  --console-file=CONSOLE-FILE    Instead of sending console output to stdout send it here
  --log-level="INFO"             Log level [DEBUG | INFO | WARN | ERROR]
  --config-dir="/Users/<user>/.graviton"
                                 The path for the log file
  --verbose ...                  How much output to send to the console
  --quiet                        Minimal console output
  --type="aws"                   The type of cloud with which graviton will interact (only aws supported).
  --private-key=""               The path to the private key.
  --stardog-properties=""        A custom stardog properties file.
  --custom-log4j=CUSTOM-LOG4J    A custom log4j file.
  --env=ENV ...                  Set an environment variable before running Stardog. The format should be key=value. This option can be used multiple times. Advanced feature.
  --memory="2g"                  The amount of memory to give the JVM that runs Stardog nodes. This will set the maximum amount of memory, the starting amount of memory, and the direct memory to
                                 this value.
  --memory-direct=MEMORY-DIRECT  The amount of direct memory to give the JVM that runs Stardog nodes.
  --memory-max=MEMORY-MAX        The maximum amount of memory to give the JVM that runs Stardog nodes.
  --memory-start=MEMORY-START    The starting amount of memory to give the JVM that runs Stardog nodes.
  --disable-security             Run the Stardog servers without security.
  --region="us-west-1"           The aws region to use [us-west-1 | us-west-2 | us-east-1 | us-east-2 | eu-central-1 | eu-west-1].
  --zk-instance-type="m3.large"  The instance type to use for zookeeper VMs.
  --sd-instance-type="m3.large"  The instance type to use for stardog VMs.
  --aws-key-name=""              The AWS ssh key name.

Args:
  <name>        The name of the deployment. It must be unique to this account.
  <sd-version>  The stardog version to associate with this deployment.
```

### `stardog-graviton help deployment destroy`
```
usage: stardog-graviton deployment destroy [<flags>] <deployment>

Destroy the deployment. This will fail if volumes exist or an instance is running.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [DEBUG | INFO | WARN | ERROR]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output
  --force                      Do not verify with the destruction.

Args:
  <deployment>  The name of the deployment.
```

### `stardog-graviton help volume new`
```
usage: stardog-graviton volume new <deployment> <license> <size> <count>

Create new backing storage.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [DEBUG | INFO | WARN | ERROR]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output

Args:
  <deployment>  The name of the deployment.
  <license>     Path to your stardog license.
  <size>        The size of each storage volume in gigabytes.
  <count>       The number storage volume. This will be the size of the stardog cluster.
```

### `stardog-graviton help volume destroy`
```
usage: stardog-graviton volume destroy [<flags>] <deployment>

This will destroy the volumes permanently.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [DEBUG | INFO | WARN | ERROR]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output
  --force                      Do not verify with the destruction.

Args:
  <deployment>  The name of the deployment.
```

### `stardog-graviton help instance new`
```
usage: stardog-graviton instance new [<flags>] <deployment> <zk>

Create new set of VMs running Stardog.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [DEBUG | INFO | WARN | ERROR]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output
  --root-volume-size=16        The size of each stardog node root volume in gigabytes.
  --no-wait                    Block until the stardog instance is healthy.
  --wait-timeout=600           The number of seconds to block waiting for the stardog instance to become healthy.
  --connection-timeout=300     The maximum number of seconds that a connection to Stardog can be idle.
  --cidr=CIDR                  The network mask to which stardog access will be limited.

Args:
  <deployment>  The name of the deployment.
  <zk>          The number of zookeeper nodes.
```

### `stardog-graviton help instance destroy`
```
usage: stardog-graviton instance destroy [<flags>] <deployment>

Destroy the instance.

Flags:
  --help                       Show context-sensitive help (also try --help-long and --help-man).
  --version                    Show application version.
  --console-file=CONSOLE-FILE  Instead of sending console output to stdout send it here
  --log-level="INFO"           Log level [DEBUG | INFO | WARN | ERROR]
  --config-dir="/Users/<user>/.graviton"
                               The path for the log file
  --verbose ...                How much output to send to the console
  --quiet                      Minimal console output
  --force                      Do not verify with the destruction.

Args:
  <deployment>  The name of the deployment.
```