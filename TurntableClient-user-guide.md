# User guide for TurntableClient program

This GUI app allows you to control the turntable's behavior in a friendly way.

## Running the program
There are no command line options for this app, just run it from the command line:
```bash
./turntableClient
```

> Note: to use all features, make sure to run the DCC server on the computer and connect it to the TurntableService program.  
> You can directly connect the TurntableClient to the TurntableService, but you will only be able to control the turntable, not the locomotives.

## Exploring the program
### Connecting to the server
You will see the following page:

[[images/help/client/home.png]]

The top toolbar contains tabs that allow you to navigate between the different application topics:
* Home and network log,
* Turntable control,
* Locomotive control,
* ...other modules to be made (depot for example).

The ellipsis button on the right side is a menu that allows you to connect/disconnect to/from the server or to exit the program.
Let's do that to explore the rest of the app.

[[images/help/client/connect01.png]]

[[images/help/client/connect02.png]]

As said before, once connected, the **home** page contains the network activity log.

[[images/help/client/log.png]]

### Using the turntable tab

Here is the base page that you should see the first time you run the app, providing the TurntableService program is running. Otherwise, you won't see the turntable state representation on the right.

[[images/help/client/turntable01.png]]

> There are not yet any warning messages to inform you that the connection between the DCC server and TurntableService doesn't exit.

You can use the **LEFT** and **RIGHT** to control the turntable at a low speed. This allows you to do precision positioning in front of tracks. Notice the activity indicator next to the **Turntable state** label.

[[images/help/client/turntable02.png]]

On the right side, there is a list of tracks. Use the **ADD TRACK** button to create new tracks:

[[images/help/client/turntable06.png]]

Use the **CURRENT** button to use the current motor position as the new track position.

Each track item has an ellipsis button, which allows you to **Delete** or **Go to** that track.

[[images/help/client/turntable03.png]]
[[images/help/client/turntable04.png]]
[[images/help/client/turntable05.png]]

### Using the locomotives tab

> This tab is a WIP.

This tab allows you to control a locomotive by sending commands to the DCC server.

First, power on the DCC network by pressing **POWER ON** the right side of the screen. The button should then be active and its text should now display "Power OFF". If it doesn't, then the DCC server isn't configured or properly connected.

[[images/help/client/locomotives01.png]]

Now, type the ID of the locomotive that you want to control on the text field on the top of the page. Then press **REFRESH** to get the current state of that locomotive (the extra functions, speed, and direction, for example).

Use the slider to move the locomotive. Speed is only changed on release of the slider thumb. Press **STOP** or put the slider to 0 to stop the locomotive.
The speed goes from 0 to 126 (careful: that's fast).

Finally, press any of the 29 little buttons to use the locomotive's extra features (headlights, klaxon, etc).

> This picture should have the right button in blue.
[[images/help/client/locomotives02.png]]