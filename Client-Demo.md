You can execute the client demo with maven:

    mvn exec:java -Dexec.mainClass="li.cryx.sr201.client.MainWindow"

The board and the computer that executed the tool must be in the same network. Since the SR-201 boards are configured to the static IP 192.168.1.100, your computer has to join that network, too.

You can change the IP address and subnet mask of the board using the [config tool](Config-Tool).

## Connect to the board

After the start you are presented with a form that lets you state two things:

1. The current IP address of the board.
2. Which protocol to use to communicate with the board.

The port field changes when choosing a protocol and cannot be changed directly.

Note that only over TCP the board sends a feedback containing the state of the relays. However, the UDP implementation tries to predict the current state by analyzing the past commands. This only works, if you are the only client that switches relays.

The "Test" button only makes sense when using TCP.

When ready press the "Connect" button.

## Switch relays.

TODO

The "Settings" button returns to the connection form.
