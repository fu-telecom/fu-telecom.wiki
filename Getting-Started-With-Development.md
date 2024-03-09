This guide teaches you how to get started as a developer of the Fuck You Telecom (FUT) GUI. Just follow the steps!

# The Steps

## Install shit

1. Install [Git](https://git-scm.com/downloads), which we use to manage versions of the GUI over time.
1. Install [Tailscale](https://tailscale.com/download), which we use to connect to FUT's server.
1. Install [Discord](https://discord.com/download), which we use to talk to each other about development stuff. Ask a member of FUT for an invite link to join our super kewl discord club.
1. Install an editor that's good for PHP projects. For example, you could install [Visual Studio Code](https://code.visualstudio.com/download) and then some extensions for PHP.

## Get access to the server

1. Ask Dale for access to the Tailscale network, then connect to it.
1. Verify that you're properly connected to the server by going to http://fuconfig.fuckyou/ in your browser. The GUI should appear.
1. Ask Dale for SSH access to the server, then SSH into it.
1. Navigate to `/var/www/fuconfig/`. This is where the live code for the GUI lives! If you edit files here, your changes will be visible at http://fuconfig.fuckyou/ almost immediately.

## Find out what work to do

1. Go to the Issues tab of this GitHub repository.
1. Look for an issue that you'd like to do.
1. Edit your local copy of the repository, then copy the changes to the server and manually test if they work.
1. After manual testing, submit a pull request to this repository. We'll review your request as soon as we can.

## Don't break things

1. Unfortunately, the server can be, um, fragile. As long as you keep your edits to `/var/www/fuconfig/`, everything should be fine - we can always roll back changes you make thanks to the magic of Git. Changes outside that directory can be much harder to fix. Please only edit that directory! (Or your home directory.)

# FAQ

* Where can I go to ask questions or get help?
  * Our Discord server! Join it!
* What language is the GUI written in?
  * PHP.
* What's the history of the GUI?
  * The GUI was originally developed by a glorious FUT comrade around 2018 or so, but she's retired from the Telecom industry now. From 2018 to 2023, almost no new dev work was done. In 2023, we decided to resurrect the old code and start patching things and adding new features again.
* What OS is the server running on?
  * Ubuntu 18 LTS.
