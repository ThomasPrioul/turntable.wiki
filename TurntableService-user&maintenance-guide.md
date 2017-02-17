The **turntableService** utility is what controls the turntable's step motor.
It is just needed to be started once and then it can be left working on its own.

The options are set during the program call from the command line, as the following program help shows:

```
Usage: ./turntableService [options]
Turntable background service
Thomas Prioul
Polytech' Tours - 2017

Options:
  -h, --help                         Displays this help.
  -v, --version                      Displays version information.
  --ip <ip>                          The IP address (and therefore the
                                     interface) to use.
  --port <port>                      The port to use for TCP communication.
  --steps <steps>                    The number of steps for the motor.
  --reverse                          Invert the motor's direction.
  --polaritySwitch <polaritySwitch>  Invert the polarity at the specified
                                     position in steps
```

Example calls:
```
# Use 192.168.1.30 as the network interface (default: localhost)
./turntableService --ip 192.168.1.30

# Use port XXXX for network communications (default: 2017)
./turntableService --port XXXX

# Use another number of steps for your application (default: 19200) and reverse the motor's direction.
# Also switch the relay for DCC polarity at step 3000.
./turntableService --steps 6400 --reverse --polaritySwitch 3000

# They can be combined
./turntableService --steps 6400 --ip 192.168.1.30 --port 2018
```

During activity, the service might be queried to add or delete tracks. Each track consists of:
* a name,
* a position (expressed in steps),
* a relay polarity (1 for normal, 0 for inverted).

The service stores this config in ~/.turntableSvcCfg which is a text file. The file can be modified manually using any text editor, prior to launching the service. The file is saved by the service on each modification.

Example file:
```
Voie 00;0;1
Voie 01;792;1
Voie 02;1600;0
Voie 03;2673;1
Voie 04;3915;0
Voie 05;5058;0
Voie 06;6394;0
Voie 07;7311;0
Voie 08;8791;0
Voie 09;9600;0
Voie 10;10407;1
Voie 11;17328;1
```