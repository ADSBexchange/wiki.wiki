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
You'll need to change the IP address after INPUT to the appropriate address.


Save: Ctrl-O and Enter and exit: Ctrl-X

```
sudo systemctl restart adsbexchange-feed adsbexchange-mlat
```


If you don't like errors in your system log you can do this modification:
```
RESULTS="--results beast,connect,localhost:30104"
change to
RESULTS=""
```

If you would like a local map display of the data including MLAT results from adsbexchange, you can install tar1090: https://github.com/wiedehopf/tar1090#tar1090
