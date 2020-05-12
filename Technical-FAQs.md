> Some technical questions about Centreon

# Contents
## Centreon Web UI
* [Get the version of Centreon Web in UI](#get-the-version-of-centreon-web-in-ui)
## Centreon Poller
* [Generate a coredump](#generate-a-coredump)
* [Generate more useful logs](#generate-more-useful-logs)

***

# Centreon Web UI

## Get the version of Centreon Web in UI
Go to the page Administration  >  About and you should get the version of Centreon Web UI and also the commit of the build

***

# Centreon Poller

## Generate a coredump
Sometime Centreon Engine or Broker may encounter some issues. This following procedure could provide some insights for further investigation if a segfault happens. Here is the way to enable coredumpctl : 

Step by step core dump activation : 
- install gdb
- inside /etc/systemd/system.conf uncomment: DumpCore=yes 
- replace: DefaultLimitCORE= by : DefaultLimitCORE=infinity
- add these lines in /etc/sysctl.conf  :
 ```
 kernel.core_pattern = |/usr/lib/systemd/systemd-coredump %p %u %g %s %t %e 
fs.suid_dumpable=2
```
- add LimitCORE=infinity  in /usr/lib/systemd/system/cbd.service just after the line User
- add LimitCORE=infinity  in /usr/lib/systemd/system/centengine.service just after the line User
- reload the confs :
```
sysctl -p 
systemctl daemon-reexec
```
- Retrieve back trace

1.  list coredumps: `coredumpctl list`
2. access to a core dump:  `coredumpctl gdb id_of_coredump`
3. get the backtrace: `bt`

The following command will store the last coredump of `/usr/bin/centengine` to a file named `filename.core`.

```
coredumpctl -o filename.core dump /usr/bin/centengine
```

## Generate more useful logs

You can add a file named /etc/centreon-broker/log-config.json containing this :

```
{
    "console": true,
    "log_path": "/tmp",
    "loggers": [
        "name": "sql",
        "level": "warning"
    ]
}
```

You have choice between several loggers:
* "core"
* "module"
* "sql"
* "config"
* "bbdo"
* "tcp"
* "tls"
* "lua"
* "perfdata"

For the level, from the higher level to the lower, you have:
* "trace"
* "debug"
* "info"
* "warn"
* "err"
* "critical"
* "off"

Here is more complete example of the log-config.json file:

```
{
	"console": true,
	"log_path": "/tmp",
	"loggers": [
		{
			"name: "sql",
			"lvl": "debug"
		},
		{
			"name: "bbdo",
			"lvl": "debug"
		},
		{
			"name: "tcp",
			"lvl": "debug"
		},
		{
			"name: "tls",
			"lvl": "debug"
		},
		{
			"name": "perfdata",
			"lvl": "debug"
		},
		{
			"name": "lua",
			"lvl": "debug"
		}
	]
}
```

It will give us more data in journalctl and some other log files in /tmp.
