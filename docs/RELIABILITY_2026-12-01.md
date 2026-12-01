# Local connection reliability

## Bedside display

Enable lwIP mDNS queries and explicitly provision the controller's stable local origin, such as `http://sleepypod.local:3000`, instead of a numeric DHCP address. Existing hardware needs a USB provisioning update; compiling firmware does not change saved credentials or the enrolled origin.

Normal HTTP polling resumes when Wi-Fi returns. Pending control commands are discarded on disconnect. Discovery does not authorize copying a key to a different controller.

`tools/package.py --build-dir <path>` can package an isolated ESP-IDF build while retaining the default `build/` behavior.

## Validation

The ESP-IDF build, firmware package, and three host tests passed. A physical display was backed up, flashed with verified image hashes, and enrolled at the stable local origin. After a separate device reboot, serial status confirmed Wi-Fi, authenticated Pod connection, fresh device/thermal status, base connection, and both alarm lists. Touch controls and recovery after a router outage remain separate physical acceptance checks.

## Related application work

The companion controller changes extend authenticated browser sessions and provide an independent local discovery responder for retained releases. Native client work preserves stable hostnames, supports system-managed Duo arrangements, and displays the active recording side in solo mode.

The detailed household repair report, actual routines, sleep-record evidence, network diagnostics, and backups are retained locally outside the repository. No physical acceptance is implied by simulator or build results.
