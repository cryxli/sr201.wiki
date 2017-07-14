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

## Jogging

The relay board supports a special command, that will close any stated relay for half a second and then release them again.

    JOG_COMMAND := BYTE CHANNEL "*".
    CHANNEL := "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "X".
    BYTE := <any one byte>.

The user manual suggests that the jog commands are BASIC_COMMANDs that close relays followed by an asterix "*". Tests have shown that the board will ignore the first byte as soon as the third byte is a "*". Therefore, only the CHANNEL byte matters.

### Example

Close first relay.

    11*
    21*
    a1*

Note, all the above commands do the same: They close relay 1 for 500 milliseconds and then open it. Or you could say that all such commands are a short-hand for the manually executed actions

    send "11"
    wait 500 ms
    send "21"

Also note that the initial state of the relay does not matter; afterwards it will be open again.

Close all relays

    1X*

The JOG_COMMAND also supports the all-channel "X"!
