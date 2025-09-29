1. I got the list of packages by using apt list --upgradable.
2. The crontab sequence of this would be 
    sudo crontab -e
    @weekly ./pkg-check.sh
3. In order to run the crontab as sudo you would have to use the sudo before the crontab -e