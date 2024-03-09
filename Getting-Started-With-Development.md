This guide teaches you how to get started as a developer of the Fuck You Telecom (FUT) GUI. Just follow the steps!

# The Steps

* Install [Git](https://git-scm.com/downloads), which we use to manage versions of the GUI over time.
* Install [Tailscale](https://tailscale.com/download), which we use to connect to FUT's server.
* Install [Discord](https://discord.com/download), which we use to talk to each other about development stuff. Ask a member of FUT for an invite link to join our super kewl discord club.
* Install some way to edit and run PHP projects. For example, you could install [Visual Studio Code](https://code.visualstudio.com/download) and then some extensions for PHP.

* Ask Dale for access to the Tailscale network, then connect to it.
* Verify that you're properly connected to the server by going to http://fuconfig.fuckyou/ in your browser. The GUI should appear.
* Ask Dale for SSH access to the server, then SSH into it.

* Navigate to `/var/www/fuconfig/`. This is where the live code for the GUI lives! If you edit files here, your changes will be visible at http://fuconfig.fuckyou/ almost immediately.

# FAQ

* What language is the GUI written in?
  * PHP.
* What's the history of the GUI?
  * The GUI was originally developed by a glorious FUT comrade around 2018 or so, but she's retired from the Telecom industry now. From 2018 to 2023, almost no new dev work was done. In 2023, we decided to resurrect the old code and start patching things and adding new features again.
* What OS is the server running on?
  * Ubuntu 18 LTS.
