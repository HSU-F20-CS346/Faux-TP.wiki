# Framework

The terminal front end for Faux-TP is built using Miguel de Icaza's Terminal-GUI API (maintained at https://github.com/migueldeicaza/gui.cs/tree/master/Terminal.Gui)

# Functionality

Terminal application allows for login authentication via username and password to connect to a specified IP. 

Once connected, the user can:
* View local files and files shared by peer (currently nonfunctional)
* Transfer files to a peer (currently nonfunctional)
* Receive files from a peer (currently nonfunctional)
* Pause / resume a transfer (currently nonfunctional)
* Cancel a transfer (currently nonfunctional)
* Disconnect from the current peer (currently nonfunctional)

Authorization key generated for client-peer exchange is stored in a whitelist with local machine persistence and automatic checking. In other words, when connecting to an IP, the authorization key for that particular peer is stored in the whitelist; when connecting to an IP any time after the first time, the authorization key will be loaded from the whitelist instead of generating a new one. This behavior allows for proper IP whitelisting and more efficient authorization.

Options menu includes the ability to save user credentials with local machine persistence as well as options selection persistence; saved user information can be cleared simply.

There is also an option to export current session history to a *.csv (currently nonfunctional)

Help menu is planned but currently unimplemented until functionality is more complete.