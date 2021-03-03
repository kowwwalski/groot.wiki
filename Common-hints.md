### Custom awk delimiter
_reading the last string from massive file with comma-delimiter and seek for just 1 value by it's position_  
`cat /path/to/file.csv | tail -1 | awk -F "," {'print $15'}`

### df with exclusion
`df -h | grep -v -E 'tmpfs|loop'`

### Convert MAC-address
_set your mac:_  
`echo $mac | awk '{print toupper($0)}' | sed s/":"/""/g | sed s/"-"/""/g`

### Colorize output in bash
```
RED='\033[0;31m'
GREEN='\033[0;32m'
NC='\033[0m' # No Color
echo -e "This is ${RED}red${NC}"
echo -e "And this is ${GREEN}green${NC}"
```

### Get BSSID
_linux (set your network name):_  
`nmcli -f SSID,BSSID,ACTIVE dev wifi list | grep -i $nwname`

_macos:_  
`/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I | grep BSSID`

### Bypass ssh/scp keycheck
`-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null`

### Catch packets and grab switch/port from it
_CDP:_  
`tcpdump -nn -v -i $en -s 1500 -c 1 'ether[20:2] == 0x2000' | grep -E 'Device-ID|Port-ID'`  
_LLDP:_  
`tcpdump -nn -v -i $en -s 1500 -c 1 'ether proto 0x88cc'|grep -E 'System Name|Subtype Interface Name'`

### Get chars count in string
`echo %your string here%|tr -d '\n'|wc -c`  
_or_  
`echo %your string here% | awk '{print length}'`

### Transform name
```
#!/bin/bash
dispname='Alexander Matrosov'

loginname=$(echo $dispname | awk '{print tolower($0)}' | sed -e 's/[[:space:]]/\./g')
echo $loginname

exit 0
```

### Get macOS uptime
`uptime | sed 's/^.*up //g' | sed 's/[^.*]days.*//g'`

### Get macOS previous shutdown reason
`log show --predicate 'eventMessage contains "Previous shutdown cause"' --last 24h`

