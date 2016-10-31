## Requirements
* Raspberry Pi Model: 3 B
* 16GB minimum SD
* latest version of Raspbian ([Link](https://www.raspberrypi.org/downloads/raspbian/))
* USB Mouse and Keyboard
* HDMI cable for display
* Ethernet cable (CAT5/6)
<p>

## Procedure
### Step 1 - Install packages

**Run command** `sudo apt-get install dnsmasq hostapd`

### Step 2 - Configure interface
**Run command** `sudo nano /etc/dhcpcd.conf`

**Add lines at bottom of file**
<p> `interface wlan0`
<p> `static ip_address=172.24.1.1/24`
<p>
**Run command** `sudo nano /etc/network/interfaces`
<p>
**Add lines at bottom of file** (add/edit lines below after “allow-hotplug wlan0”)
<p> `iface wlan0 inet static`
<p> `address 172.24.1.1`
<p> `netmask 255.255.255.0`
<p>
**Comment out the existing line to match below** <p>
`# wpa-conf /etc/wpa_supplicant/wpa-supplicant.conf`
<p>
**Run command** `sudo service dhcpcd restart`
<p>
**Run command** `ifconfig`
<p>
Confirm wlan0 now has a static ip of 172.24.1.1
<p>
<p>
## Step 3 - Configure hostapd
**Run command** `sudo nano /etc/hostapd/hostapd.conf`

**Add lines below to the file**
<p>
`interface=wlan0` <p>
`driver=nl80211` <p>
`ssid=”enter what you want SSID to be”` <p>
`hw_mode=g` <p>
`channel=1` <p>
`macaddr_acl=0` <p>
`auth_algs=1` <p>
`ignore_broadcast_ssid=0` <p>
`wpa=2` <p>
`wpa_key_mgmt=WPA-PSK` <p>
`wpa_passphrase=”what you want password to be”` <p>
`wpa_pairwise=CCMP` <p>
`rsn_pairwise=CCMP` <p>
<p>
<p>
**Run command** `sudo /usr/sbin/hostapd /etc/hostapd/hostapd.conf` <p>
<p>
You should now see the SSID being broardcasst as a hotspot, use Ctrl+C to stop this action
<p>
## Step 4 - Run hostapd config at boot
**Run command** `sudo nano /etc/default/hostapd` <p>
**Un-comment and change to match the following line**
`DAEMON_CONF=”/etc/hostapd/hostapd.conf”`
<p>
## Step 5 - Configure dnsmasq
**Run command** `sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig`
**Run command** `sudo nano /etc/dnsmasq.conf`
<p>
**Add lines below to the file**
<p>
`interface=wlan0` <p>
`bind-interfaces` <p>
`server=8.8.8.8` <p>
`domain-needed` <p>
`bogus-priv` <p>
`dhcp-range=172.24.1.50,172.24.1.150,12h` <p>
<p>
## Step 6 - Setup ipv4 forwarding
**Run command** sudo nano /etc/sysctl.conf
remove “#” from line net.ipv4.ip_forward=1 and save
<p>
**Run command** `sudo sh –c “echo 1 > /proc/sys/net/ipv4/ip_forward”`
<p>
## Step 7 - NAT between eth0 and wlan0
**Run command** `sudo iptables –t nat –A POSTROUTING –o eth0 –j MASQUERADE` <p>
**Run command** `sudo iptables –A FORWARD –i eth0 –o wlan0 –m state -- state RELATED,ESTABLISHED –j ACCEPT` <p>
**Run command** `sudo iptables –A FORWARD -i wlan0 –o eth0 –j ACCEPT` <p>
<p>
### Confirm configuration
**Run command** sudo iptables –t nat –S(should show the below)
<p>
`-P PREROUTING ACCEPT` <p>
`-P INPUT ACCEPT` <p>
`-P OUTPUT ACCEPT` <p>
`-P POSTROUTING ACCEPT` <p>
`-A POSTROUTING –o eth0 –j MASQUERADE` <p>
<p>
**Run command** sudo iptables –S
<p>
`-P INPUT ACCEPT` <p>
`-P FORWARD ACCEPT` <p>
`-P OUTPUT ACCEPT` <p>
`-A FORWARD –i eth0 –o wlan0 –m state --state RELATED,ESTABLISHED –j ACCEPT` <p>
`-A FORWARD –i wlan0 –o eth0 –j ACCEPT` <p>

*now to have them applied every reboot

**Run command** `sudo sh –c “iptables-save > /etc/iptables.ipv4.nat”` <p>

*create file to get dhcpcd to run what we just created

**Run command** `sudo nano /lib/dhcpcd/dhcpcd-hooks/70-ipv4-nat` <p>
*type the below and save
`iptables-restore < /etc/iptables.ipv4.nat` <p>
<p>
You can check without rebooting via below commands: <p>
**Run command** `sudo service hostapd start` <p>
**Run command** `sudo service dnsmasq start` <p>
<p>
*you should now be able to see your SSID, connect and get traffic. Will admit I always had to reboot to get it to work. I also like to reboot as the boot menu lets you know about obvious errors.
<p>
### Reboot and connect to SSID





## Sources
[hackaday.io](https://hackaday.io/project/10638-raspberry-pi-3-wifi-access-point)