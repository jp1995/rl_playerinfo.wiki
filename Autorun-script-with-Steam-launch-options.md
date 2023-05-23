On Windows, you can use the Steam launch options to automatically run the rlpi script when you start the game.

Add the following to launch options and modify accordingly.

`cmd /c start python "path_to_rlpi.py" & cmd /c start /b "path_to_RocketLeague.exe" %command%`

Windows has some limitations when it comes to running things in parallel in a single cmd window (which is how %command% handles it). This solution can sometimes dump some *interesting* errors but everything appears to work nicely.

Of course, it's cleaner to run the script as a Windows service.