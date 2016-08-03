With this I mean the commands that are used to change the state of the relays, or switched pins, respectively.

## Basic commands

The basic commands consist all of two bytes. You do not have to terminate them with any additional byte, newline, e.g.

    BASIC_COMMAND := STATE CHANNEL.
    STATE := "1" | "2".
    CHANNEL := "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "X"

The first byte indicates the new state of the relay:

1. Pull / close relay
2. Release / open relay

The second byte indicates which relay to switch. The relays are numbered from 1 to 8. You can also send a capital X that will switch all relays at once.

### Examples

Close second relay

    12

Release all relays

    2X

## Timed commands

You can tell the board to execute any of the basic commands only for a certain amount of time.

    TIMED_COMMAND := BASIC_COMMAND ":" TIMEOUT.
    TIMEOUT := <2 digits>.

The TIMEOUT indicates how many seconds the command should be executed.

### Examples

Close relay 3 for 5 seconds

    13:05

Open relay 1 for 20 seconds

    21:20

