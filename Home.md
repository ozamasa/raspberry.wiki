Welcome to the raspberry wiki!

## SDカードにコピー

```
diskutil list
diskutil unmountDisk /dev/disk2
cd /Users/ozamasa/Downloads/
sudo dd bs=1m if=2016-11-25-raspbian-jessie.img of=/dev/rdisk2
```

## ラズパイ起動したら最初にやる

1. ロケール変更
2. wifiつなぐ
3. 設定変更


## ミラーサイトに変更

```
sudo vi /etc/apt/sources.list
```

```
#deb http://mirrordirector.raspbian.org/raspbian/ jessie main contrib non-free rpi
deb http://ftp.jaist.ac.jp/raspbian/ jessie main contrib non-free rpi
```

```
sudo apt-get update
sudo apt-get upgrade
```

## 謎のエラーが出るので回避

```
sudo vi /etc/rsyslog.conf
```

```
`#daemon.*;mail.*;\`
`#   news.err;\`
`#   *.=debug;*.=info;\`
`#   *.=notice;*.=warn   |/dev/xconsole`
```

```
sudo /etc/init.d/rsyslog restart
```

## awscli

```
sudo pip install awscli
sudo aws configure
```

## soracom

```
sudo apt-get install wvdial usb-modeswitch
curl -O http://soracom-files.s3.amazonaws.com/connect_air.sh
chmod 755 ./connect_air.sh
mv ./connect_air.sh ./raspberry/connect_air.sh
```

## camera

```
git clone https://github.com/ozamasa/raspberry.git
```

## bme280

```
sudo apt-get install i2c-tools
sudo apt-get install python-smbus
i2cdetect -y 1
git clone https://github.com/ozamasa/BME280.git bme280
```

# crontab

```
crontab -e

05 12 * * * /sbin/reboot
*/5 *  *  *  * sudo /home/pi/raspberry/connect_air.sh
*/5 *  *  *  * sh /home/pi/raspberry/camera.sh
*/5 *  *  *  * python bme280/Python27/bme280_sample.py

```




