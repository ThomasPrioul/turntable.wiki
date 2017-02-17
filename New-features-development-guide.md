So, you want to enhance the code from this project? You're on the good page.
Here you will find a description of how the 2 pieces of software were made. This will help you in the development of new features.

Let's start with TurntableService, which is the simplest of both programs.

# Developing new features for TurntableService

## Get to know the source

Here is a screenshot of the file tree of this project.

[[images/dev/turntableService/file_tree.png]]  

As you can see, there are only 6 header files and 4 source files. That's not very hard to go through.

### main.cpp
Let's explore from the main.cpp to the used sub-objects.
```cpp
#include "turntableservice.h"

int main(int argc, char *argv[])
{
    qRegisterMetaType<int32_t>("int32_t"); // Needed for Qt meta engine, for QFuture
    TurntableService app(argc, &argv);

    auto result = app.initialize();
    if (result == AppInitResult::HelpRequested ||
        result == AppInitResult::VersionRequested)
        return EXIT_SUCCESS;
    else if (result == AppInitResult::Error)
        return EXIT_FAILURE;

    return app.exec();
}
```

Not much to see here. We create an application object which will have an event loop, started by the call to `app.exec()`. Before that, we process the command line arguments in `app.initialize()`. Depending on the arguments, the program shall stop or continue.

### turntableapplication.h
Let's explain in a simplified way, how the app works.

```cpp
#include <QCoreApplication>
#include "turntablenetwork.h"
#include "turntablemotor.h"
#include "turntabletracks.h"

//! Possible results for Application initialization method
enum class AppInitResult { Ok, Error, VersionRequested, HelpRequested };

/*!
    \class TurntableService
    \brief The TurntableService class represents the core object of the turntable service application.

    This class manages command line argument parsing, as well as initialization and linking between its submodules.
    For example, the class will capture the motor events to send appropriate network messages.
*/
class TurntableService : public QCoreApplication
{
public:
    // Pass argc and argv by reference or a segfault will happen when calling QCoreApplication::arguments() in initialize().
    explicit TurntableService(int& argc, char** argv[]);

    //! Processes all command line arguments and initializes the application.
    AppInitResult initialize();

private slots:
    // Network event handlers
    void clientConnected();
    void clientDisconnected();
    void messageReceived(const std::vector<char> &rawMessage);

    // Motor event handlers
    void motorMovementNotification(int32_t newPosition);
    ...
private:
    bool isClientConnected;
    TurntableMotor motor;
    TurntableNetwork network;
    TurntableTracks tracks;
    ...    
};
```

Here we can see that the **TurntableService** class has three main sub-objects:
* a TurntableMotor instance,
* a TurntableNetwork instance,
* and a TurntableTracks instance.

**TurntableTracks** manages the tracks configuration file. **TurntableMotor** provides functions and events related to the motor's control, while **TurntableNetwork** provides a `sendMessage` function and three events (connected, disconnect, messageReceived).

The **TurntableNetwork** class doesn't do any parsing on its own. It uses a **CircularBuffer** internally to keep track of all received characters. Whenever `\r` or `\n` is received, a `messageReceived` event is emitted.

All event handlers are registered in the **TurntableService** `initialize()` function.

Parsing is done inside the **TurntableService** `messageReceived` event handler. Here is a sample of the lengthy function: 
```cpp
void TurntableService::messageReceived(const std::vector<char> &rawMessage)
{
    std::string msg(rawMessage.begin(), rawMessage.end());

    if (startsWith(msg, query::stop)) {
        motor.stop();
    }
    else if (startsWith(msg, query::reset)) {
        motor.resetAsync();
    }
    else if (startsWith(msg, query::position)) {
        if (isClientConnected) {
            std::ostringstream output;
            output << notif::position << motor.pos() << '\n';
            network.sendMessage(output);
        }
    }
    else if (startsWith(msg, query::sendConfig)) {
        if (isClientConnected) {
            std::ostringstream output;
            output << notif::beginSendConfig << '\n';
            for (auto i : tracks.getTracks()) {
                output << notif::trackDefinition << '"' << i.first << "\" " << i.second << '\n';
            }
            output << notif::endSendConfig << '\n';
            network.sendMessage(output);
        }
    }
    else if (startsWith(msg, query::nbSteps)) {
        if (isClientConnected) {
            std::ostringstream output;
            output << notif::nbSteps << ' ' << motor.steps() << '\n';
            network.sendMessage(output);
        }
    }
}
```

It's just a simple check on the beginning of the string. You just need to pay attention to the order of the if conditions, because some messages are prefixes of others.

The network messages are defined **networkconfig.h**
```cpp
namespace NetworkConfig  {
    // All commands end up with \n, \r is not mandatory
    namespace Query {
        const std::string reset = "RR";
        const std::string stop = "RS";
        const std::string move = "RD"; // RD <pos>
        const std::string moveToTrack = "RD track"; // RD track "<trackname>"
        const std::string moveToPosition = "RD pos"; // RD pos <pos>
        const std::string position = "RP";
        const std::string sendConfig = "RC"; // RC
        const std::string nbSteps = "RI steps"; // RI steps
        const std::string addTrack = "RV add"; // RV add "<trackName>" <pos>
        const std::string deleteTrack = "RV del"; // RV del "<trackName>"
    }

    namespace Notification {
        const std::string moveStarted = "SD start";
        const std::string moveStopped = "SD stop";
        const std::string resetStarted = "SR start";
        const std::string resetStopped = "SR stop "; // SR stop <success: 0 or 1>
        const std::string position = "SP "; // SP <pos>
        const std::string beginSendConfig = "SC begin"; // SC begin
        const std::string endSendConfig = "SC end"; // SC end
        const std::string nbSteps = "SI steps"; // SI steps <nbSteps>
        const std::string trackDefinition = "SV "; // SV "<trackname>" <pos>
        const std::string addTrack = "SV add "; // SV add "<trackname>" <pos>
        const std::string deleteTrack = "SV del "; // SV del "<trackname>" <pos>
    }
}
```

## Adding a new network command to TurntableService

- Define two new strings in networkconfig.h, one for the client command and one for the server response (query and notification).
- In TurntableService::messageReceived(), add a new if statement in the body of the function, to handle this type of request (use startsWith function).
- Still in this method, parse the line using a std::istringstream. Get the possible arguments from the line and call methods on the motor, for example.
- If you have an answer to send, create a std::ostringstream and construct your message. Use network.sendMessage(streamVar) to send the string to the client.

## Adding a new command line parameter to TurntableService

All command line parameters are parsed in TurntableService::initialize().

- Create a new QCommandLineOption object. There are different constructors for "flag-only" parameters and options that actually have a parameter that comes next, that needs to be retrieved. You can have several names for the same option (-o & --options, for example).
- Add this QCommandLineOption object to the QCommandLineParser object:
```cpp
parser.addOptions({ ipOption, portOption, stepsOption, reverseOption, polarityOption, <YOUR_OPTION> });
```
- Test if the flag is present and parse the contents of the parameter (if any):
```cpp
if (parser.isSet(ipOption)) {
    const QString ipArg = parser.value(ipOption);
    if (!networkAddr.setAddress(ipArg)) {               
        return AppInitResult::Error;
    }
    // Do Something here
}
```

# Developing new features for TurntableClient

## Get to know the source

Here is a screenshot of the file tree of this project (excluding header files).

[[images/dev/turntableClient/file_tree.png]]  

There are a lot more files than in TurntableClient, but not so much more lines of code, only 2000 against 1000.

### Backend C++ files

Similar to TurntableService, the main.cpp code just creates a **TurtableApplication** instance where all the work is done in an event loop.  
There is a **DccClientNetwork** class, which works the same as the turntableService network class. It features the same functions and events, except it's a client and not a server. Therefore it has connectToHost and disconnectFromHost methods.  

The **clientsettings** class manages and store the connection settings for the server (ip and port). Similar to turntableService, see [[TurntableService-user&maintenance-guide]], it stores this information in a text file in ~/.turntableClientCfg. It is a one-line file like this:
```
192.168.XXX.XXX;20XX
```

The IP and port are separated by a semicolon.

The important classes are in the **controllers** and **models** folders.
In the controllers, you will find two classes : **TurntableController** and **LocoController**.
These classes are the backends for the HMI. They provide properties that the HMI can bind too, while also featuring important application code.

While in TurntableService the parsing of the received commands is done by the application object, in TurntableClient, the messages are broadcasted to controllers who decide what to do with every message they receive. Every controller also has direct access to the app and network objects through a TurntableApplication object pointer.

The controllers inherit **IController**, which gives them a few class members that are useful for development, such as a pointer to the application object. This could be decoupled, but for now, it isn't.

### Front-end QML files

All the HMI files are stored in the **views** folder. There is also a main.qml in the project root, which defines the ApplicationWindow layout (simplified-version below):
```qml
ApplicationWindow {
    id: window; height: 480; width: 800;

    header: ToolBar {
        id: header
        RowLayout {
            TabBar {
                id: bar
                TabButton { text: qsTr("Home") }
                TabButton { text: qsTr("Turntable") }
                TabButton { text: qsTr("Locomotives") }
            }

            ToolButton {
                contentItem: Image {
                    source: "qrc:/images/menu.png"
                }
                onClicked: optionsMenu.open()

                Menu {
                    id: optionsMenu
                    MenuItem {
                        text: app.connected ? qsTr("Disconnect") : qsTr("Connect")
                        onTriggered: { /* ... */ }
                    }

                    MenuItem {
                        text: qsTr("Exit")
                        onTriggered: { /* ... */ }
                    }
                }
            }
        }
    }

    StackLayout {
        currentIndex: bar.currentIndex

        HomeView { id: homeView }
        TurntableView { id: turntableView; enabled: app.connected; }
        LocomotivesView { id: locomotivesView; enabled: app.connected }
    }
}
```

## Adding a new controller to TurntableClient

- Create a new class in the **controllers** folder. Inherit **IController** and QObject and use the **Q_INTERFACES()** macro in the header file.  
Take example from **TurntableController** to do that.

- Reimplement the **messageReceived** slot and connect it to the app's event in the constructor.  
Again, take example from **TurntableController**.

Your controller can now receive messages and parse them to do whatever you want.

- Implement your various objects in your class. Expose the objects you want to the QML front-end, by using the **QPROPERTY()** macro and by implementing getters, setters, and valueChanged signals.
Once again, get inspired from **TurntableController.h**.

- To expose lists to QML ListViews, you need to use a QQmlPropertyList object, that wraps your QList. This is a bit annoying but it's one of the simplest ways to do it. This is used in both already coded controllers, so get inspired again.

- Create a QML file that will be your controller page (create it in the **views** folder). Instantiate this QML object in main.qml, next to the other controllers.  
Provide a way to reach that controller, by adding a TabButton or using another layout for the ApplicationWindow.

- Use layouts as much as possible in your QML files (GridLayout, ColumnLayout, RowLayout). Layouts are handy to organize your graphical items, and can change flowdirection on the fly. Check how the turntable page panes go from side by side to one on top of the other, as you change the aspect ratio to a portrait one.