You'll need SSH access to another Linux / Raspberry Pi on the same network.

Install the feed scripts:
 https://github.com/adsbxchange/adsb-exchange#obtaining-and-using-the-scripts

To edit the feed script configuration, use the following command:
```
sudo nano /etc/default/adsbexchange
```

```
INPUT="127.0.0.1:30005"
change to:
INPUT="192.168.XX.XX:30005"
and
INPUT_TYPE="dump1090"
change to:
INPUT_TYPE="radarcape_gps"
```

Save: Ctrl-O and Enter and exit: Ctrl-X

You'll need to change the IP address after INPUT to the appropriate address.