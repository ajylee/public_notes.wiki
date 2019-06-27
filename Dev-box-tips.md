# MacOS

## IntelliJ rst plugin 

The rst plugin needs LC_ALL env var to be set. Otherwise it may complain that docutils in unavailable (this is a bug in the error reporting as of [version 192.5281.24](https://plugins.jetbrains.com/plugin/7124-restructuredtext-support/update/64271)).

MacOS only sets LANG as of Mojave by default. To set the env var, you can run 
~~~sh
sudo launchctl setenv LC_ALL us_en.UTF-8
~~~
For persistence over reboots, create a launch agent in ~/Library/LaunchAgents according to this [StackOverflow answer](
https://stackoverflow.com/questions/25385934/setting-environment-variables-via-launchd-conf-no-longer-works-in-os-x-yosemite/26586170#26586170).
