After you've built jWakfu you'll need to modify the Wakfu game client to connect to your own machine instead.

## Configuration file
Wakfu loads its configuration from `config.properties` found in `./game/` relative to the installation directory (defaults to `C:\Users\Bart\AppData\Local\Ankama\Wakfu` on Windows).

The configuration file provides various keys that you won't need to change except for one: `dispatchAddresses`.

## Changing the host
To edit the endpoint, you'll have to modify the `dispatchAddresses` entry. By default, this value is `dispatch.platforms.wakfu.com:5558;80`. This defines a hostname with a number of ports separated by `;`. To make it connect to localhost, simply change the line to `dispatchAddresses=localhost:5558;80`.

## Avoiding updater overwrites
When you launch the Wakfu game updater, it'll overwrite the edited configuration file. To avoid that, copy `config.properties` to `config-local.properties` and edit that file as described in **Changing the host**.

To run Wakfu with your custom `config-local.properties`, you'll have to modify the run script. On Windows, you can find `win32.bat` and `win64.bat` in the `./game` folder relative to the installation path. These two look like this:

```
java -Xmx1G -Xms1G -Djava.library.path=natives/win32/x86 -cp "lib/*" com.ankamagames.wakfu.client.WakfuClient
```

The Linux variant will most likely look the same. Copy the file and call it something like `run-local.bat` on Windows or `run-local` on Linux. Make the contents look like this:

```
java -Xmx1G -Xms1G -Djava.library.path=natives/win32/x86 -cp "lib/*" com.ankamagames.wakfu.client.WakfuClient -c config-local.properties
```

The last part, `-c config-local.properties`, makes the game load the properties from your own configuration instead and skips the updater. You can still run the real game without it ever changing your files so you can run them side-by-side this way.