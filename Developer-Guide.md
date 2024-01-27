This guide teaches you how to get started as a developer of the FUT GUI. We're still figuring a lot of stuff out, so this page will be pretty sparse for now.

# Useful info we know so far

* Most of the GUI is written in [PHP](https://www.php.net/).
* The GUI was originally developed by a FUT comrade around 2018 or so, and she's retired from the Telecomms industry now. From 2018 to 2023, almost no new dev work was done, so we're largely working with legacy code here.
* We're using [Tailscale](https://tailscale.com/) to connect to the FUT server. To get access to the network, ask Dale to let you in.
* The FUT server is running Ubuntu. You can SSH into it to do things. You can also use [`scp`](https://en.wikipedia.org/wiki/Secure_copy_protocol) to download files from it.
* The code that's running in prod is located at `/var/www/fuconfig/` on the server.
  * Editing that code will immediately result in changes in prod. No need to reboot the server.
* To open the GUI, just go to http://fuconfig.fuckyou/ while connected to the FUT network.

# Recommended tools

* If you're on Windows: Install [WSL 2](https://learn.microsoft.com/en-us/windows/wsl/) running the [latest Ubuntu LTS release](https://apps.microsoft.com/detail/9PN20MSR04DW?hl=en-US&gl=US)
  * Reasoning: Windows doesn't have [SSH](https://en.wikipedia.org/wiki/Secure_Shell) or [SCP](https://en.wikipedia.org/wiki/Secure_copy_protocol) built in, and you need those to get into the server and download things from it. WSL will give you access to those. That being said, if WSL isn't your thing, you can download Windows versions of that stuff instead.
* [VS Code](https://code.visualstudio.com/)
  * Reasoning: VS Code is a fantastic, well-supported editor that has oodles of useful extensions.
  * [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph)
    * Reasoning: Git Graph is a great extension for managing Git stuff. It makes visualizing and editing the Git repo easier.