On MacOS X, Apache PATH can be setup by editing `/System/Library/LaunchDaemons/org.apache.httpd.plist`:

```xml
<key>EnvironmentVariables</key>
<dict>
  <key>PATH</key>
  <string>/bin:/usr/bin:/opt/local/bin</string>
</dict>
```

Steatite needs it to be set to include `mkdir`, `file` and `anytopnm`. 
