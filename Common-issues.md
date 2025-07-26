## What if SWM does not run?

Consider upgrade SWM by `pip install -U swm-android`.

If upgrade does not work, remove the baseconfig file at `~/.swm/config.json`.

Run initialization by `swm init`.

Examine if all requirements for running SWM have met.

If all the steps above does not work, please create a new issue in this repo.

## How to connect to a wireless/remote device?

See [this comment](https://github.com/me2sy/MYScrcpy/issues/14#issuecomment-3094617940).

## On macOS, `psutil` seems not functioning and showing up an error message containing "net_connections"

You would need root to list network connections of other processes on macOS using `psutil`.

This error message would be converted into warning in the future release, and will be eventually resolved if there is a way to find the control port of an active `scrcpy` session with a non-root user.

See [this issue](https://github.com/giampaolo/psutil/issues/1219).

