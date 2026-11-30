# Stored Wi-Fi networks

The firmware keeps one file per known network in SPIFFS at `/Networks/<SSID>.txt`.
Files here are uploaded with the SPIFFS image, so a network can be pre-loaded
before flashing. Real `*.txt` files are git-ignored: they contain Wi-Fi passwords.

To pre-load a network, copy `MySSID.txt.example` to `<your SSID>.txt` and edit it.
Normally you don't need to: add networks from the sensor's configuration page instead.

File format, one value per line (see `ConfigWifi::writeNetworkInfoToSPIFFS`):

1. SSID
2. Security type, as returned by `ConfigWifi::getEncryptionType` (e.g. `WPA2_PSK`)
3. User name, only when the security type is `WPA2_Enterprise`
4. Password
5. Static IP, or `-1` to use DHCP on first connection
6. Default gateway, or `-1`
7. Subnet mask, or `-1`
8. Failure count (`-1` before the first connection)

Keep the full path short: SPIFFS limits names to about 31 characters.
