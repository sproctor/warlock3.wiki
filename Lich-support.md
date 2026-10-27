Lich acts as a mediator between a frontend and the server. It just requires a client to be able to specify a host, port, and key on the command line, or to be able to connect to a custom server.

# Connect via Lich Launcher
Use the below method to utilize the Lich Launcher to save credentials and launch Warlock3 for you.
1. Launch the Lich5 launcher in your normal manner.
2. Choose the "Manual Entry" tab
3. Fill out your username & password and click connect
4. Select the character of your choosing.
5. Leave client selection on "Stormfront|Wrayth"
6. Check "Custom launch command" checkbox and then enter in the command entry appropriate for your OS below:
    * Linux:
        ```sh
        /usr/bin/warlock --host localhost --port %port% --key %key%
        ```
    * Windows (be sure to change the user name in path):
        ```
        C:\Users\ReplaceUser\AppData\Local\Programs\warlock\warlock.exe --host localhost --port %port% --key %key%
        ```
    * MacOS:
        ```sh
        /Applications/Warlock.app/Contents/MacOS/Warlock --host localhost --port %port% --key %key%
        ```
7. Leave the working directory entry blank.
8. Hit Play

Warlock should launch and connect to the game.

# Connect via Warlock
Use the below method to utilize Warlock3 directly to save credentials and launch Lich automatically in the background. Do note, you need to have previously connected to a character and have it show in your list of characters prior to doing these steps.
1. Open Warlock
2. Select the edit "pencil" icon to the right of the saved credential you wish to have use Lich.
3. Turn on the Enable slider
4. Fill in the "Lich/proxy launch command" box for each OS, path to Ruby and Lich5 may need adjust according to location on your computer:
    * Linux/MacOS:

        DragonRealms:
        ```sh
        {home}/.rbenv/shims/ruby {home}/lich-5/lich.rbw -g {host}:{port} --stormfront --dragonrealms --gtk
        ```
        Gemstone IV:
        ```sh
        {home}/.rbenv/shims/ruby {home}/lich-5/lich.rbw -g {host}:{port} --stormfront --gemstone --gtk
        ```
    * Windows:

        DragonRealms:
        ```
        C:\Ruby4Lich5\3.4.2\bin\ruby C:\Ruby4Lich5\Lich5\lich.rbw -g {host}:{port} --stormfront --dragonrealms
        ```
        Gemstone IV:
        ```
        C:\Ruby4Lich5\3.4.2\bin\ruby C:\Ruby4Lich5\Lich5\lich.rbw -g {host}:{port} --stormfront --gemstone
        ```
5. Click OK
6. Hit the enter icon next to character to attempt to connect.

Warlock should now attempt to connect to the game.

# Additional Tips
Lich commands don't play nicely with our type ahead limiter. You will either need to set the type ahead to 0 (in Settings > General, select the specific character to modify), or in Settings > Aliases, add an alias of `^;.*` to `/send $0`.