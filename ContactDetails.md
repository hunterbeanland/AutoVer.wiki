# Contact / Support

If AutoVer is not detecting a changed file or or not backing up a file then this may be due to exclusive write locks on the file - preventing any application from reading it. To determine exactly what is happening, check the AutoVerLog.txt and AutoVerServiceLog.txt files in the C:\\ProgramData\\AutoVer folder (or for Windows XP: C:\\Documents and Settings\\All Users\\Application Data\\AutoVer). There is a button called View Log in the Application Settings screen to take you directly to it. Any errors will be shown in this log. If you wish to see all of the excruciating details of what AutoVer is doing, then tick Debug in the Application Settings screen. AutoVer also write any fatal errors (not that there are any bugs in AutoVer\!) to separate files named ErrorLog\*.txt. The Windows Event Viewer may also shed light on fatal errors, go to Control Panel, Administrative Tools, Event Viewer, Windows Application logs, any "AutoVer..." or ".NET Runtime" errors or events.

&nbsp;

If you are still having issues then drop me a line, and don't forget to paste in any appropriate log information.

&nbsp;

**Written by:** Hunter Beanland

**AutoVer website:** [http://www.beanland.net.au/autover/](<http://www.beanland.net.au/autover/>)

**Issues and suggestions:** https://github.com/hunterbeanland/AutoVer/issues

&nbsp;

[Donate via PayPal ](<https://www.paypal.com/cgi-bin/webscr?cmd=\_xclick\&bn=wa\_dw\_2.0.0\&business=hunter@beanland.net.au\&item\_name=AutoVer%20Donation\&return=http://beanland.net.au/AutoVer\&undefined\_quantity=0\&no\_shipping=0\&no\_note=0\&tax=0\&currency\_code=AUD\&charset=UTF-8>)


***
_Created with the Personal Edition of HelpNDoc: [Free Kindle producer](<https://www.helpndoc.com/feature-tour/create-ebooks-for-amazon-kindle>)_
