## Web

AMPM has been fully integrated with the [fldc.lamping-pairing.admin webapp](https://github.com/local-projects/fldc.lamp-pairing-admin)

## Socket.io versions

As of ```Socket.IO 3.1.0```, the ```v3``` server is now able to communicate with ```v2``` clients. A ```v3``` client is still not be able to connect to a ```v2``` server though. ```AMPM``` uses versions ```1.4.5``` -- ```v2``` and ```v1``` of socket.io are backwards compatible. In an ideal world, we update the ```socket.io``` module in ```ampm``` to the latest. 

## Chrome vs Chromium 

The ```persistence.js``` class takes the launch command from the ```ampm.json``` file and spawns a [child process](https://nodejs.org/api/child_process.html), storing the ```PID``` to monitor the application. Launching chrome with the ```Launch Command```, the ```PID``` stored from the child process immediately exits. I haven't quite looked into what's going on under the hood with chrome, but found that this is not the situation with Chromium. Without the correct ```PID```, all the ```Persistence``` features (i.e. heartbeats, up time, etc) do not work. 

``` javascript
this._appProcess = child_process
      .spawn(parts[0], parts.slice(1), {
        cwd: path.dirname(parts[0]),
      })
      .on(
        "exit",
        _.bind(function () {
          logger.info("Exit");
          this._appProcess = null;
        }, this)
      )
      .on(
        "error",
        _.bind(function (err) {
          logger.error(
            "Application could not be started. Is the launchCommand path correct?"
          );
          this._appProcess = null;
        }, this)
      );
```

Install chromium
```
choco install chromium
```
## Hot keys

* ```shift``` + ```esc``` pulls up Google Chrome Task Manager, and you can find the PID of your web app. 

## Wishlist

* Update socket.io version on ampm 