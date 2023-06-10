By default the plugin pushes data to localhost:8371

However, the rlpi service can be moved to an external machine (like a raspberry pi).

To do this, simply head to the Bakkesmod Settings (F2) -> Plugins and find MatchDataScraper from the list. Then edit the IP accordingly and make sure to press the Enter button with your mouse. The change will take effect immediately.

![image](https://github.com/jp1995/rl_playerinfo/assets/8545997/00b75117-1fd7-4b14-b934-f8bca9e783de)

Now when you run the script on your remote machine, you should be able to see it receiving data.

You may need to allow the connection through a firewall, although it should be fine over a LAN connection.

### ## NOTE: If you want to run the script on some version of Linux, make sure to read the relevant wiki page.