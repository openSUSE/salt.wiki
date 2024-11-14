# Enable debug / trace logging
## What
Set the log level of some or all salt components to `debug` or `trace`. `trace` logs a *lot* of information, it can be hard to find the needle in the haystack. It's recommended to start with `debug` and only use `trace` if `debug` is not enough.

## When
Increasing the log level is always a good idea when debugging salt. Just remember to turn it off afterwards as logging slows programs down and fills up the disk.

## How
Replace `debug` with `trace` for even more logging. All locations below are on the system that's being debugged unless noted otherwise.
### Salt Master & Salt API
```
echo 'log_level: debug' >/etc/salt/master.d/zzz-debug.conf
systemctl restart salt-master salt-api
```
The logs are located at `/var/log/salt/master` and `/var/log/salt/api`.

### Salt API only
```
echo 'ExecStart=/usr/bin/salt-api --log-file-level=debug' >/etc/systemd/system/salt-api.service.d/logging.conf
systemctl restart salt-api
```
The log is located at `/var/log/salt/api`.

### Salt Minion
```
echo 'log_level: debug' >/etc/salt/minion.d/zzz-debug.conf
systemctl restart salt-minion
```
The log is located at `/var/log/salt/minion`.

### Salt Bundled Minion (`venv-salt-minion`)
```
echo 'log_level: debug' >/etc/venv-salt-minion/minion.d/zzz-debug.conf
systemctl restart venv-salt-minion
```
The log is located at `/var/log/venv-salt-minion.log`.

### Salt SSH
On the Salt Master:
```
cat >/etc/salt/master.d/zzz-salt-ssh-debug.conf <<EOF
ssh_minion_opts:
    log_file: ../../../../../var/log/salt-ssh.log
    log_level: debug
EOF
systemctl restart salt-master
```
The log is located on the _Salt SSH-controlled system_ at `/var/log/salt-ssh.log`

# Inspecting Salt Events
## What
The Salt Master has an `EventPublisher` that publishes events on a bus. It's possible to connect to this bus and read the events as they are happening.

## When
This is very useful when working with beacons and/or reactors. It's also a general tool to take a look at the communication as it shows not only which Salt jobs are published, but also the responses.

## How
`salt-run` is only available on the Salt Master.

### One line per entry, very useful for automated analysis
```
salt-run state.event | tee salt-events.txt
salt-run state.event | while read -r tag data; do
    echo $tag
    echo $data | jq .
done
```
### Multiple lines per entry, easier to read for human analysis
```
salt-run state.event pretty=True | tee salt-events.txt
```
### Blocking until given tag is matched
```
salt myminionid system.reboot
salt-run state.event 'salt/minion/myminionid/start' count=1 && echo 'Reboot finished'
```

# Debug State Rendering
## What
SLS files are first rendered and then applied to the system. It's possible to see the result of the rendering steps without doing applying the SLS file.

## When
States can't be applied due to rendering errors or during the development of new states.

## How
```
salt myminionid slsutil.renderer salt://path/to/state.sls
salt-call --local slsutil.renderer /absolute/path/to/state.sls
```

By specifying `default_renderer=jinja`, only Jinja templating is evaluated. The result is (by default) YAML.
```
salt myminionid slsutil.renderer salt://path/to/state.sls default_renderer=jinja
salt-call --local slsutil.renderer /absolute/path/to/state.sls default_renderer=jinja
```
# Further Reading
1. https://docs.saltproject.io/en/latest/topics/troubleshooting/
2. https://docs.saltproject.io/salt/user-guide/en/latest/index.html