```
[git clone]
git clone git@github.com/snoopspy/nexmon.git
git clone git@gitlab.com/gilgil/packet-inject-test.git

[prepare]
bash
cd ~/gilgil/nexmon
git switch bcm43596a0-9.96.17-lineageos21
export NDK_ROOT=/root/Android/Sdk/ndk/r11c
source setup_env.sh

[build]
make

[nexutil]
cd ~/gilgil/nexmon/utilities/nexutil
make
make install

[libnexmon.so]
cd ~/gilgil/nexmon/utilities/libnexmon
make
make install

[firmware patch]
/root/gilgil/nexmon/patches/bcm43596a0/9.96.4_sta_c0/nexmon
make
make install-firmware

[packet-inject-test build]
source /root/gilgil/android-build/android.profile
cd ~/gilgil/packet-inject-test/src
make
adb push ~/gilgil/packet-inject-test/bin/packet-inject-test /data/local/tmp
adb push ~/gilgil/packet-inject-test/bin/beacon8.pcap /data/local/tmp
[packet-inject-test test]

[adb shell test]
setenforce 0
ifconfig wlan0 down
ifconfig wlan0 up
export LD_PRELOAD=libnexmon.so
nexutil -m2
nexutil -c1
nexutil -d
nexutil -k1
cd /data/local/tmp
./packet-inject-test wlan0 beacon8.pcap 100 500000 100
```