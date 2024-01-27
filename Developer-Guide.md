This guide teaches you how to get started as a developer of the FUT GUI. We're still figuring a lot of stuff out, so this page will be pretty sparse for now.

Useful info we know so far:

* We're using [Tailscale](https://tailscale.com/) to connect to the FUT server. To get access to the network, ask Dale to let you in.
* The FUT server is running Ubuntu. You can SSH into it to do things. You can also use [`scp`](https://en.wikipedia.org/wiki/Secure_copy_protocol) to download files from it.
* The code that's running in prod is located at `/var/www/fuconfig/` on the server.
  * Editing that code will immediately result in changes in prod. No need to reboot the server.
* To open the GUI, just go to http://fuconfig.fuckyou/ while connected to the FUT network.