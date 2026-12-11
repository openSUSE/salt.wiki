### Issue

```
17:48:32  Planning failed. OpenTofu encountered an error while generating this plan.
17:48:32
17:48:32  ╷
17:48:32  │ Error: failed to connect: dial tcp [...:...:...]:12345: connect: connection refused
17:48:32  │
17:48:32  │   with provider["registry.opentofu.org/dmacvicar/libvirt"],
17:48:32  │   on main.tf line 83, in provider "libvirt":
17:48:32  │   83: provider "libvirt" {
17:48:32  │
17:48:32  ╵
```

**Resolve**:

Restart `libvirtd-tcp` on the VM host machine.

### Issue
```
Caused by: java.io.IOException: Cannot run program "git" (in directory "/home/jenkins/workspace/..."): Failed to exec spawn helper: pid: 25639, exit code: 1, error: 0 (none) 
Possible reasons:
  - Spawn helper ran into JDK version mismatch
  - Spawn helper ran into unexpected internal error
  - Spawn helper was terminated by another process
Possible solutions:
  - Restart JVM, especially after in-place JDK updates
  - Check system logs for JDK-related errors
  - Re-install JDK to fix permission/versioning problems
  - Switch to legacy launch mechanism with -Djdk.lang.Process.launchMechanism=VFORK

	at java.base/java.lang.ProcessBuilder.start(ProcessBuilder.java:1170)
	at java.base/java.lang.ProcessBuilder.start(ProcessBuilder.java:1089)
	at hudson.Proc$LocalProc.<init>(Proc.java:252)
	at hudson.Proc$LocalProc.<init>(Proc.java:221)
	at hudson.Launcher$LocalLauncher.launch(Launcher.java:994)
	at hudson.Launcher$ProcStarter.start(Launcher.java:506)
	at org.jenkinsci.plugins.gitclient.CliGitAPIImpl.launchCommandIn(CliGitAPIImpl.java:2835)
	... 16 more
Caused by: java.io.IOException: Failed to exec spawn helper: pid: 25639, exit code: 1, error: 0 (none) 
Possible reasons:
  - Spawn helper ran into JDK version mismatch
  - Spawn helper ran into unexpected internal error
  - Spawn helper was terminated by another process
Possible solutions:
  - Restart JVM, especially after in-place JDK updates
  - Check system logs for JDK-related errors
  - Re-install JDK to fix permission/versioning problems
  - Switch to legacy launch mechanism with -Djdk.lang.Process.launchMechanism=VFORK
```

**Resolve**:

Restart the Jenkins Agent on the Jenkins Salt Worker VM:

```
systemctl restart swarmplugin
```

### Issue

```
01:28:22  │ Error: error creating libvirt volume for cloudinit device salt-shaker-...-cloudinit-disk: storage volume 'salt-shaker-...-cloudinit-disk' exists already
01:28:22  │ 
01:28:22  │   with module.salt-shaker-products-testing.module.salt_testenv.module.host.libvirt_cloudinit_disk.cloudinit_disk[0],
01:28:22  │   on /home/jenkins/workspace/manager-salt-shaker-.../results/.../main.tf line 134, in resource "libvirt_cloudinit_disk" "cloudinit_disk":
01:28:22  │  134: resource "libvirt_cloudinit_disk" "cloudinit_disk" {
01:28:22  │ 
01:28:22  ╵
```

**Resolve**:

SSH into the VM host and remove all libvirt resources associated with that instance:

```
# Note - this removes all VMs that contain "salt-shaker"
# Use exact names to remove individual VMs!
clean-env.sh salt-shaker
```