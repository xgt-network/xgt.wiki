# Running XGTD in the background with systemd

This guide outlines running xgtd via a _`systemd` template_, which allows a user to easily add, start, and stop multiple XGT instances, running in the background of a machine using systemd.

For more information on systemd, it is encouraged to read about it [here](https://man7.org/linux/man-pages/man1/systemd.1.html).

## Set up

Create a file using the root user here:

`/etc/systemd/system/xgtd_instance@.service`

Into it, we create a _systemd service template_. This template must be tailored to your XGT configuration, as currently the user will choose where their installation of systemd is.

Pay specific attention to the `User`, `Group`, `WorkingDirectory` fields, The WorkingDirectory field must contain the `Rakefile`, as systemd will use it to execute `rake run`.

The `User` must have access to the `WorkingDirectory`.

```
[Unit]
Description=xgtd-instance-%i
After=network.target
Before=shutdown.target

[Service]
User=your-user
Group=your-user
WorkingDirectory=/whereever-you-put-xgt
ExecStart=/bin/bash -lc "XGT_INSTANCE_INDEX=%i rake run"
TimeoutAbortSec=5
KillSignal=SIGABRT

[Install]
WantedBy=multi-user.target
```

Once this file is set up, an XGT instance can be created and controlled using the following commands:
```bash
# Create a new instance (#2)
sudo systemctl enable xgtd_instance@2
# Start the instance #2
sudo systemctl start xgtd_instance@2
# Restart instance #2
sudo systemctl restart xgtd_instance@2
# Stop instance #2
sudo systemctl stop xgtd_instance@2

# Create a new instance (#3)
sudo systemctl enable xgtd_instance@3
# Start the instance #3
sudo systemctl start xgtd_instance@3
# Restart instance #3
sudo systemctl restart xgtd_instance@3
# Stop instance #3
sudo systemctl stop xgtd_instance@3
```

See the [systemctl man page](https://man7.org/linux/man-pages/man1/systemctl.1.html) for more options