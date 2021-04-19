## What should I do?

So you're having a problem with Cinnamon, or you've uncovered some nasty bug.  What should you do about it?

### Check existing issues:

Have a look at [Cinnamon Issues](https://github.com/linuxmint/Cinnamon/issues).  You can search by keywords, and maybe find someone who has already encountered the same problem as you.  If so, there could already be some resolution or answer for it.  You can click the "subscribe" button on the issue page to get email notifications if any progress or updates are made to the issue - note, you will need to open a Github account to do this.

If you can't find anything there...

### Try out the latest version:

Cinnamon has a very rapid development pace.  Many bugs are created, discovered, and fixed before half of us know what happened.  It could be the problem you're having has already been resolved in the latest build of Cinnamon.  If you're running Mint or Ubuntu and want to try out the latest (updated daily,) check out [Installing Cinnamon nightlies](https://github.com/linuxmint/Cinnamon/wiki/Trying-out-the-latest-Cinnamon-without-building-it.).  Many other distros also have up-to-the-minute builds and packages (Arch users check out the AUR, for instance.)  See if your issue still exists after updated to the latest and greatest Cinnamon.  If it does, then...

### Open a new issue:

Go back to [Cinnamon Issues](https://github.com/linuxmint/Cinnamon/issues).  Go ahead and create a [new issue](https://github.com/linuxmint/Cinnamon/issues/new).  Try to be as descriptive as possible, and if possible,

* Tell us what Linux distro you're running (Mint 19, Ubuntu 18.04, etc...)
* Provide the version of Cinnamon you're running (`cinnamon --version` from the terminal, or if you followed the previous instructions, say 'running nightlies')
* Provide exact steps to reproduce the error
* Tell us what you _expected_ to happen
* Tell us what _actually_ happened
* Attach logging output from ~/.xsession-errors or /var/log/syslog

Note that you *don't* have to always include all of this information. For example, if your issue is about Cinnamon crashing under certain circumstances, you don't have to say "I expect Cinnamon to not crash" - we all know that and it sounds stupid. In this case though it would be beneficial to try to get a GDB trace. 

### Getting a GDB trace after a Cinnamon crash
- Ensure symbols from Cinnamon are installed from your distribution's repositories. On Mint, this would be the `cinnamon-dbg` package.
- If using Mint, check System Reports (mintreport in bash), and see if a trace is already generated. Select the most recent Cinnamon entry, and click "Pastebin". Attach this URL to the issue. If no trace was generated, download [this script](https://github.com/linuxmint/Cinnamon/blob/master/utils/cin-debug-run) and give it executable permissions, and follow the remaining steps.
- First, ensure you have a fallback DE installed such as Mate. Switch to another TTY (CTRL + ALT + F1) and kill the current Cinnamon process. Login, and enter `kill -9 $(pidof cinnamon)`. Switch back (CTRL + ALT + F7 in Mint and Ubuntu).
  - This allows us to get the Cinnamon fallback prompt which will help revive Cinnamon correctly after we're done. Once back in the fallback session, move the prompt out of the way, and don't click "No".
- Go to the directory you downloaded cin-debug-run, and in bash enter `cin-debug-run cinnamon --replace`. Try to reproduce the issue that occurred when it crashed. If it crashes, you should see a trace, which the developers can use to fix the bug. Copy it to a file and attach it to your Github issue. 
- If you find yourself stranded with no window borders, go back to the other TTY and run `DISPLAY=:0 cinnamon-launcher`.

By opening a new issue, you will be automatically subscribed to that issue, and receive notifications of any updates to it by the development team or other users.  Don't hesitate to add more information if you discover something else - every little bit can help towards solving a problem.

### Now what?

So you've created a new issue.  Hopefully, very shortly, your issue will be confirmed as a bug.  Do not open more issues on it!  All we can ask is that you remain patient while the issue is sorted out.  Some issues may only take a few minutes to fix, while others can vex us for days or even weeks before finding a solution.

### I've got a suggestion to improve Cinnamon

By all means, file an issue for it - again, being as descriptive as possible, and if one exists, provide examples of similar functionality.  Please understand that not every suggestion will make it into Cinnamon.  If you feel like trying your hand at implementing it yourself, by all means, check out the [Linux Mint Developer Guide](https://linuxmint-developer-guide.readthedocs.io/en/latest/index.html). Also be sure to check out the [Cinnamon spices website](https://cinnamon-spices.linuxmint.com/) for applets, themes and extensions that others have made.

### Other resources

Feel free to connect to `irc.spotchat.org` with your favorite IRC client, and join us on `#linuxmint-help` if you have other questions for which you might need immediate assistance.

You can also go to the [forums](http://forums.linuxmint.com/viewforum.php?f=208) and ask questions there.