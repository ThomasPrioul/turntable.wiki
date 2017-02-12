The **turntableService** utility is what controls the turntable's step motor.
It is just needed to be started once and then it can be left working on its own.

The options are set during the program call from the command line, as the following program help shows:

```
Usage: ./turntableService [options]
Turntable background service
Thomas Prioul
Polytech' Tours - 2017

Options:
  -h, --help       Displays this help.
  -v, --version    Displays version information.
  --ip <ip>        The IP address (and therefore the interface) to use.
  --port <port>    The port to use for TCP communication.
  --steps <steps>  The number of steps for the motor.
```

Example calls:
```
# Use 192.168.1.30 as the network interface (default: localhost)
./turntableService --ip 192.168.1.30

# Use port XXXX for network communications (default: 2017)
./turntableService --port XXXX

# Use another number of steps for your application (default: 19200)
./turntableService --steps 6400

# They can all be combined
./turntableService --steps 6400 --ip 192.168.1.30 --port 2018
```