# Environment variables

Edit ```~/Library/LaunchAgents/environment.plist```.  The file should look like this:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>my.startup</string>
	<key>ProgramArguments</key>
	<array>
		<string>sh</string>
		<string>-c</string>
		<string>
                    launchctl setenv VARIABLE1 VALUE1
                    launchctl setenv VARIABLE2 VALUE2
                    launchctl setenv VARIABLE3 VALUE3
                    ...
                </string>
	</array>
	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>
```
The environment variables set in ```environment.plist``` should be available on next login.  Alternatively, the following script can be used to load the variables:
```bash
launchctl unload ~/Library/LaunchAgents/environment.plist && \
launchctl load ~/Library/LaunchAgents/environment.plist && \
echo SUCCESS || launchctl error $?
```