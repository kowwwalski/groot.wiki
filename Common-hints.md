### Custom awk delimiter
_reading the last string from massive file with comma-delimiter and seek for just 1 value by it's position_  
`cat /path/to/file.csv | tail -1 | awk -F "," {'print $15'}`

### df with exclusion
`df -h | grep -v -E 'tmpfs|loop'`

### Check temp no lm-sensors
`cat /sys/class/thermal/thermal_zone*/temp | sed 's/\(.\)..$/.\1C/'`

### Convert MAC-address
`echo $mac | awk '{print toupper($0)}' | sed s/":"/""/g | sed s/"-"/""/g`

and reverse:  
`echo $mac | sed 's/../&:/g;s/:$//'`

### Copy files from subfolders by extension
`find . -name \*.xls -exec cp {} newDir \;`

### Bash redirect
`bash -c 'diff <(cat $file1 | cut -d "," -f 1 | sed s/\"//g | sort) <(cat $file2 | cut -d " " -f 1 | sort)'`

### Clear screen
`/bin/echo -e "\x1b\x5b\x48\x1b\x5b\x32\x4a\c"`

### Find patterns from 1 file in another one
`grep -oFf pattern_file search_file | grep -voFf - pattern_file`

### Check free disk space
```
#!/bin/bash
# check if free disk space more than 10GB

# get result as clean integer in kilo's:
freekilos=$(df -k ~ | tail -1 | awk '{print int($4)}')

if [ $freekilos -gt 10000000 ]; then
  echo "You've got enough space"
else
  echo "You DON'T have enough space"
fi
```

### Colorize output in bash
```
RED='\033[0;31m'
GREEN='\033[0;32m'
NC='\033[0m' # No Color
echo -e "This is ${RED}red${NC}"
echo -e "And this is ${GREEN}green${NC}"
```

### Multiple rename by template
```
#!/bin/bash
for file in *.ext
do
    mv "$file" "${file%%.*}-appended-text.ext"
done
```

### Remove EXIF from all files in folder
_need to install mogrify (imagemagick)_  
```
#!/bin/bash
ls | while read element
do
    mogrify -strip -taint $element
done
```

### Random touch files
```
#!/bin/bash
ls | while read element
do
    touch $element
    sleep $[ ($RANDOM % 120) + 1 ]s
done
```

### Create encrypted archive
```
#!/bin/bash
echo "Input new archive name(*.zip):"
read arch
echo "Set folder path:"
#set the full path to save directory tree
read folder
zip -er $arch $folder
```

### Run all shell-scripts from folder and subfolders
```
#!/bin/bash
dir=$(dirname "$0")
shopt -s dotglob

find $dir/* -prune -type d | while IFS= read -r d; do
    script=$(ls $d | grep -i ".*.sh$")
    (cd $d && exec ./$script)
done
```

### Get BSSID
_linux (set your network name):_  
`nmcli -f SSID,BSSID,ACTIVE dev wifi list | grep -i $nwname`

_macos:_  
`/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I | grep BSSID`

### macOS get saved WiFi pwd
```
#!/bin/bash
echo "Type network name:"
read network
security find-generic-password -ga $network | grep "password:"
```

### Bypass ssh/scp keycheck
`-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null`

### Catch packets and grab switch/port
_CDP:_  
`tcpdump -nn -v -i $en -s 1500 -c 1 'ether[20:2] == 0x2000' | grep -E 'Device-ID|Port-ID'`  
_LLDP:_  
`tcpdump -nn -v -i $en -s 1500 -c 1 'ether proto 0x88cc'|grep -E 'System Name|Subtype Interface Name'`

### Get chars count in string
`echo %your string here%|tr -d '\n'|wc -c`  
_or_  
`echo %your string here% | awk '{print length}'`

### sed in section
`cat %inputfile% | sed -e "/%section_start%/,/%section_end%/ s/%template%/$var/"`

### sed multiple
`cat %inputfile% | sed "s/, /\n/g; s/\'//g; s/\[//g; s/\]//g"`

### Transform name
```
#!/bin/bash
dispname='Alexander Matrosov'

loginname=$(echo $dispname | awk '{print tolower($0)}' | sed -e 's/[[:space:]]/\./g')
echo $loginname

exit 0
```

### Codepage manipulations
```
#chcp from cp1251 to utf-8 for 1 file
iconv -f CP1251 -t utf-8 %inputfile% > %outputfile%
#
#multiple
find . -type f -name '*.php' -print -exec iconv -f euc-kr -t utf-8 {} -o {}.utf8 \;
#
#cd path-to-source-directory
find . -name "*.srt" -exec iconv -f CP1256 -t UTF-8 {} -o path-to-target-directory/{} \;
```

### Get macOS uptime
`uptime | sed 's/^.*up //g' | sed 's/[^.*]days.*//g'`

### Get macOS previous shutdown reason
`log show --predicate 'eventMessage contains "Previous shutdown cause"' --last 24h`

### Reboot printer
```
#!/bin/bash
echo "Set printer name:"
read prn
snmpset -v 1 -c public $prn ".1.3.6.1.2.1.43.5.1.1.3.1" i 4
```

### Reset printer
**Warning! This command resets printer to factory defaults**
```
snmpset -v1 -c public %printer% 1.3.6.1.2.1.43.5.1.1.3.1 i 6
```