After starting a capture with Wireshark, do the following in the (Ubuntu) terminal:
```
sudo dhclient -r
sudo dhclient
```
This both releases and renews the DHCP IP address.