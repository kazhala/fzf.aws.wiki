All EC2 related actions support alternate profile and region. You could either configure them
through the `fzfaws.yml` config file or you could pass in command line options. The command line
option takes higher precedence and will override the config file settings.

```sh
fzfaws ec2 start --profile
```

Configure `fzfaws.yml` to set default profile and region for all EC2 actions, this will override
the global settings of profile and region. In the example below, the default profile and us-east-1 will
be used for all other services, but EC2 service will use the rootprofile profile and ap-southeast-2
by default.

```yaml
global:
  profile: default
  region: us-east-1
services:
  ec2:
    keypair: ~/.ssh
    profile: rootprofile
    region: ap-southeast-2
```

## SSH into instance

Reference individual option flag through the help manual `fzfaws ec2 ssh -h`.

The connection to all instances uses fall back, Public DNS -> Public IP -> Private IP.

Before running any commands below, make sure that you have followed the instructions
[here](https://github.com/kazhala/fzf.aws/wiki#inform-fzfaws-the-location-to-look-for-ssh-pem-keys)
to inform `fzfaws` where your keypair/pem keys are located.

Alternatively, you could specify the path to the key.

```sh
fzfaws ec2 ssh --path ~/.ssh/keypair.pem
```

### Connecting to an instance

Without any arguments:

1. Select an instance
2. You will be connected to the instnace using the user `ec2-user`

```sh
fzfaws ec2 ssh
```

Change the default user, maybe when connecting to an ubuntu machine.

```sh
fzfaws ec2 ssh --user ubuntu
```

Let's say in your aws environment, most machine is ubuntu, you could configure the `fzfaws.yml`
config file to always have the `--user ubuntu` flag, and yet you could still override this setting using `--user` flag
if you want to switch to different user.

```yaml
services:
  ec2:
    keypair: ~/.ssh
    default_args:
      ssh: --user ubuntu
```

### Tunnelling

`fzfaws` support 2 forms of tunnelling. Under the hood, both are using the `ssh -A` flag
to enable the ssh key forwarding. Hence before attempting to run any of it, make sure to add
the key to ssh-agent.

```sh
ssh-add -K [Your key path]
```

#### Manual

Just like `ssh`, you could give `fzfaws` the `-A` flag to enable the key forwarding
and then you can manually connect to other instance.

```sh
fzfaws ec2 ssh -A
```

#### Fuzzy select both

Using the `-t` or `--tunnel` flag will enable you select 2 instance. The first one
being the jump box and the second one being the destination instance. You could
specify an optional user name to connect to the second instance.

The connection to the second instance uses fall back, DNS -> public IP -> private IP.

```sh
# connect to the first instance using the user name cloud_user and the destination using ubuntu.
fzfaws ec2 ssh --user cloud_user --tunnel ubuntu
```

In the demo, the "default-ubuntu" only accepts connection through the security group associated with
"default-general" machine, we cannot directly connect to the ubuntu machine.

![demo](https://github.com/kazhala/gif/blob/master/fzfaws-demo-wiki-ssh.gif)

## Starting instances

Reference individual option flag through the help manual `fzfaws ec2 start -h`.

Without any arguments:

1. Select instances (support multi selection)
2. Selected instance will be started

```sh
fzfaws ec2 start
```

You could wait for EC2 start operation to complete, checkout [#waiting-for-ec2-operation-to-complete](#waiting-for-ec2-operation-to-complete).

![demo](https://github.com/kazhala/gif/blob/master/fzfaws-wiki-ec2-start.gif)

## Stopping instances

Reference individual option flag through the help manual `fzfaws ec2 stop -h`.

Without any arguments:

1. Select instances (support multi selection)
2. Selected instance will be stopped

```sh
fzfaws ec2 stop
```

If the instance support hibernate. Note: don't add `--hibernate` for no reason, `fzfaws`
can't detect `--hibernate` failure.

```sh
fzfaws ec2 stop --hibernate
```

You could wait for EC2 stop operation to complete, checkout [#waiting-for-ec2-operation-to-complete](#waiting-for-ec2-operation-to-complete).

## Terminating instances

Reference individual option flag through the help manual `fzfaws ec2 terminate -h`.

Without any arguments:

1. Select instances (support multi selection)
2. Selected instance will be terminated

```sh
fzfaws ec2 terminate
```

You could wait for EC2 terminate operation to complete, checkout [#waiting-for-ec2-operation-to-complete](#waiting-for-ec2-operation-to-complete).

## Reboot instance

Reference individual option flag through the help manual `fzfaws ec2 reboot -h`.

Without any arguments:

1. Select instances (support multi selection)
2. Selected instance will be rebooted

```sh
fzfaws ec2 reboot
```

## Listing EC2 information

Checkout the dedicated [section](https://github.com/kazhala/fzf.aws/wiki#extending-functionalities)
for extending `fzfaws` functionalities which explains how and why for the `ls` commands.

The `ls` command will just print out information without doing any actions.

Consult the help manual to see the available options.

```sh
fzfaws ec2 ls --help
```

## Waiting for EC2 operation to complete

_The wait behaviour is configured through fzfaws.yml waiter section, consult the default config file's comment for more details._

In most EC2 related operations, you can apply `--wait` flag to wait for the operation
to complete before exiting `fzfaws`.

```sh
fzfaws ec2 start --wait
```

It is recommended to set --wait as the default args in the config file so you don't need to explicitly specify it, you can always stop the wait be hitting ctrl-c.

```yaml
services:
  ec2:
    keypair: ~/.ssh
    waiter:
      delay: 10
      max_attempts: 60
    default_args:
      start: --wait
      stop: --wait
      terminate: --wait
```