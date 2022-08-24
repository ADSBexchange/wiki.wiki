NOTE: this page is only valid if fr24 sent / provided a receiver box, if you bought a pi yourself, just use these instructions instead: <https://github.com/ADSBexchange/feedclient/>


You will need SSH access to another Linux / Raspberry Pi on the same network.

### Install the feed scripts:
 https://github.com/ADSBexchange/feedclient/

Edit the feed script configuration, use the following command:
```
sudo nano /etc/default/adsbexchange
```

```
INPUT="127.0.0.1:30005"
change to:
INPUT="192.168.X.XX:30334"
and
INPUT_TYPE="dump1090"
change to:
INPUT_TYPE="radarcape_gps"
```
You will need to change the IP address after INPUT to the appropriate address.

Save: Ctrl-O and Enter and exit: Ctrl-X

After saving the changes, restart the feed client:
```
sudo systemctl restart adsbexchange-mlat adsbexchange-feed
```


If you would like a local map display of the data you can install tar1090: https://github.com/wiedehopf/tar1090#tar1090

### Disabling MLAT:

Please disable MLAT unless for some reason the synchronization works for you, check here:
https://map.adsbexchange.com/mlat-map/

```
sudo systemctl disable --now adsbexchange-mlat
```

Addendum: The output from 30334 looks like beast with radarcape_gps timestamps, but the timestamps don't increase for each message as they should. Apparently FR24 somehow replaces the timestamps so MLAT won't work.
Maybe there are different version out there who knows.