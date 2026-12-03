SadServers Troubleshooting Solutions

A log of Linux troubleshooting scenarios and incident resolutions practiced on SadServers.

1. Rogue Process Filling Up Disk

Problem

A developer's test script is continuously writing to /var/log/testing.log, consuming disk space.

Investigation

Confirmed the log file is actively growing:

tail -f /var/log/testing.log


2026-12-03 04:01:42.832115 token: 611869713
2026-12-03 04:01:43.132546 token: 1981804193


Located the Python process using ps aux:

ps aux | grep testing


admin  588  0.0  1.8  12508  8384 ?  S  04:01  0:00 /usr/bin/python3 /home/admin/testing.py


Verified that PID 588 was the exact process holding /var/log/testing.log open:

fuser /var/log/testing.log


Resolution

Terminated the process gracefully with SIGTERM:

kill 588


Verification

Confirmed the process is no longer running (ps -p 588) and did not respawn.

Confirmed /var/log/testing.log stopped growing.
