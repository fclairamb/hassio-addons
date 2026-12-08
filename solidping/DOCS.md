# SolidPing

SolidPing monitors websites, APIs and servers (HTTP, ping, DNS, TLS, TCP, heartbeats and
40+ other check types), publishes status pages, opens incidents and pages whoever is on
call. Everything is stored in SQLite under the add-on's data folder, which Home Assistant
backs up with the add-on.

## First login

1. Start the add-on, then open the **Log** tab.
2. Find the `First login` line: it shows the password of `admin@solidping.io`.
3. Click **Open Web UI** (port 4000) and sign in. You are asked to choose a new password.

## Configuration

The add-on has no options of its own. Configure SolidPing from its web interface, see the
[documentation](https://solidping.io/docs).

Set the address people use to reach SolidPing in its settings, so that links in alerts
and status pages point to the right place.

## Ping checks

ICMP checks need the `NET_RAW` capability, which the add-on requests.

## Support

Issues: https://github.com/fclairamb/solidping/issues
