The SD Card image that was downloaded and prepared in ["Preparing a Raspberry Pi 3"](Preparing-a-Raspberry-Pi-3) contains a pre-installed copy of _zipgateway_. _zipgateway_ is an application which allows IP clients to contact and control nodes in a Z-Wave network. Through _zipgateway_ each node on the Z-Wave network behaves as an IP device. In order to work, _zipgateway_ requires a Z-Wave Bridge Controller to be connected to the Raspberry Pi, as explained in ["Hardware Requirements"](Hardware-Requirements).

In the SD Card image, _zipgateway_ is controlled by means of a startup script - which needs to be run as _root_. To start _zipgateway_ you type:

``` bash
$ sudo /etc/init.d/zipgateway start
```

To stop _zipgateway_ you type:

``` bash
$ sudo /etc/init.d/zipgateway stop
```

***

The script starts and stops the ```zipgateway``` binary that is installed at ```/usr/local/sbin/zipgateway``` with the configuration options specified in ```/usr/local/etc/zipgateway.cfg```. The configuration options allowed in the file, as well as general documentation on _zipgateway_ is available in _zipgateway_'s ```man``` page:

``` bash
$ man zipgateway
```

***

The script also configures _zipgateway_ to output a log at ```/tmp/zipgateway.log```. You can examine the log file  with the ```less``` pager by typing:

``` bash
$ less -R /tmp/zipgateway.log
```

You can also follow the log while _zipgateway_ is running by typing:

``` bash
$ tail -f /tmp/zipgateway.log
```