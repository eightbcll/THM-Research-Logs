
![[Pasted image 20261201202947.png]]

src : https://tryhackme.com/room/wififundamentalsandrecon
## Learning Objectives

- Explain how wireless networks operate, including access points, stations, BSSIDs, ESSIDs, channels and frequency bands.
- Describe the main 802.11 frame types and why beacons and probe requests matter to an attacker.
- Put a wireless interface into **monitor mode** and deal with the processes that interfere with it.
- Enumerate every network in range across **both** the 2.4 GHz and 5 GHz bands using `airodump-ng`, and interpret its output.
- Identify hidden networks, uncover their names and join one to reach what the cloaking was concealing.

## Prerequisites

Familiarity with the Linux command line is assumed. No prior wireless knowledge is required, and no wireless adapter is needed, because the lab environment simulates its radios in software. On real hardware monitor mode is not universal, so an assessment depends on a card and driver that support it. The `aircrack-ng` suite, `hashcat`, `mdk4` and `wpa_supplicant` are pre-installed, along with the remaining utilities the module relies on.


# How WI-FI works
---

Wi-fi is defied by IEE 802.11 family of standards. 

- A wireless network involves two categories of devices. 
- The access Point (AP) creates the network and bridges wireless client to the wired network behind it.
	- A domestic router performs this role.

The Station (STA) is any client device that connects to an access point from laptops , printers and phones.
	A station that has completed the connection process is described as associated.


#### BSSID VS ESSID VS SSID

Three terms describe the identity of a wireless network and are routinely conflated.

| Term  | What it is                                                                      | Example             |
| ----- | ------------------------------------------------------------------------------- | ------------------- |
|       |                                                                                 |                     |
| BSSID | The mac address of the APs radio.                                               | `F0:9F:C2:71:22:15` |
| ESSID | The human-readable **network name** shown in a device's list of networks.       | CorpNet             |
| SSID  | The name field itself. In practice "SSID" and "ESSID" are used interchangeably. | CorpNet             |


A single network such as CorpNet may be advertised by several access pointsPasted image 20261202001543.png
	- Each with distinct BSSID to maintain coverage across a site.
	- The count of access points is therefore the count of BSSIDs, and the count of networks is the count of ESSIDs.
![[Pasted image 20261201210812.png]]


#### Channels and Frequency Bands

A frequency band is simply a range of frequencies used for wireless connections .
For Wi-fi we have 3 main frequency bands :

 **1. 2.4 GHz**

- **Longer range:** Travels further and passes through walls more easily.
- **Slower speeds:** Generally offers less throughput.
- **More congestion:** Many devices use this band.
- Usually has channels 1–13, depending on the region.
- Channels 1, 6 and 11 are commonly used because they avoid overlapping with each other.

**2. 5 GHz**

- **Shorter range:** Doesn't travel through walls as effectively as 2.4 GHz.
- **Faster speeds:** Supports higher data throughput.
- **Less congestion:** Has more available channels.


 **3. 6 GHz**
- Introduced with Wi-Fi 6E and supported by Wi-Fi 7.
- Offers more available channels.
- Generally experiences less interference and congestion.
- Supports high-speed wireless connections.

A channel is a smaller section of a frequency band. 
	- e.g 2.4GHz band cound have multiple channels .
	- Instead of every Wi-Fi network using the entire band, networks can operate on different channels.

## **3. What is an index?**

An **index** is a number used to identify or locate something in a sequence.

In Wi-Fi, channel numbers act as indexes.

For example:

|Channel (index)|Centre frequency|
|---|---|
|1|2412 MHz|
|2|2417 MHz|
|3|2422 MHz|
|4|2427 MHz|
|5|2432 MHz|
|6|2437 MHz|

Every time the channel number increases by 1, the centre frequency increases by 5 MHz.
The channel number doesn't mean 1 MHz, 2 MHz, or 6 MHz. It simply identifies a particular channel.



![[Pasted image 20261201214721.png]]


# 802.11 Frame
---
An **802.11 frame** is a unit of data transmitted between devices over a Wi-Fi network.
Think of it like a packet, but specifically designed for wireless communication.
For example, when your laptop communicates with your Wi-Fi router, they exchange 802.11 frames.

#### The Three Frame Classes

The IEEE 802.11 standard divides wireless frames into three main categories:

###### 1.) Management Frames
Used to establish, maintain and terminate wireless connections.
Examples:

- Beacon: Access point announces its network.
- Probe Request: Device searches for Wi-Fi networks.
- Authentication: Device authenticates with an access point.
- Deauthentication: Connection authentication is terminated.

###### 2.) Control Frames
Help manage the transmission of data between wireless devices.
Examples:

- ACK: Acknowledges successful frame reception.
- RTS: Request to Send.
- CTS: Clear to Send.

###### 3.)Data Frames
Carry actual user data across the wireless network.
Examples:

- Web browsing traffic.
- File transfers.
- Application data.




## Beacon Frames

A **Beacon frame** is a management frame that an access point (router) periodically broadcasts to announce that its Wi-Fi network exists.

An access point advertises its presence by broadcasting beacon frames.
	Typically around ten times per second.
	
Each one carries:
- the access points BSSID 
- the network ESSID unless network is configured to withhold it
- The operational channel 
- supported data and security config in use 

Which is everything a nearby device requires in order to decide whether and how to connect.

```
A scanner enumerating nearby networks is, for the most part, receiving these beacons. Passive scanning is possible precisely because of this behaviour, since most networks announce themselves continuously and are therefore discoverable without transmitting anything at all.
```

## Probe Requests


A probe request is a management frame sent by a wireless client (phone , device) when it searches from Wi Fi networks.

- Instead of waiting for a router to announce itself the device asks "Is there a device named CorpNet nearby"
- A probe response is the reply sent by the access point when it receives matching Probe request.
- An access point that hosts a probed network replies with a **probe response**, carrying much the same information as a beacon

![[Pasted image 20261201232408.png]]

## Authentication, Association and Deauthentication

There are two stages to joining a Wi-Fi network and one main frame for ending the authenticated relationship.

Authentication is the first stage.
	Your phone communicates with the access point to establish authentication
	The exhange uses Authentication management frames

Association
	After authentication , client sends an Association Request to access point
	Basically saying authentication complete, now i want to join network

Deauthentication
	Terminates the authenticated relationship between the station and access point
		Phone can send it or access point
		e.g disconnecting from wifi



# Monitor mode
---

A wireless interface must be reconfigured before it can be used to observe networks it is not connected to.

#### Managed vs Monitor mode

- A wireless interface operates at managed mode by default.
- In this mode the radio behaves as an ordinary client associating with a single access point
- This is unsuitable for recoinnaissance which requires visibility of all traffic rather than filtered subset.

- Monitor mode removes filtering
- An interface in monitor mode passively captures every 802.11 frame it receives on its channel irrespective of the network or device frames belongs to.
- So beacons. probe requests ., authentication handshakes and ordinary traffic reach capture layer.

#### Dealing With Interfering Processes

Services such as Network manager run continuously to keep a wireless interface connected , scanning for networks and returning the radio as they do. 

```
The activity conflicts with monitor mode and produces unreliable captures.
The aircrack-ng suite provides airmon-ng, which both changes the mode of an interface and terminates the processes that would otherwise interfere. Begin by identifying what is running
```

```
╰─❯ sudo airmon-ng check

Found 2 processes that could cause trouble.
Kill them using 'airmon-ng check kill' before putting
the card in monitor mode, they will interfere by changing channels
and sometimes putting the interface back in managed mode

    PID Name
   1046 NetworkManager
   1061 wpa_supplicant
```

Each of these is a standard Linux host and they are worth taking in the order the check lists them.


```
Understanding the four processes
These processes help Linux manage wireless networking.

2. avahi-daemon

Advertises and discovers services on your local network.
Example: Discovering network printers and other local devices using mDNS.


2. NetworkManager

Manages your network connections.
Example: Connecting your laptop to your home Wi-Fi and managing network interfaces.

3. wpa_supplicant

Handles wireless authentication and association with access points.
Example: Helping your laptop connect to a WPA2-protected Wi-Fi network.

4. dhclient

A DHCP client that requests an IP address from a DHCP server.
Example: Your router assigns your laptop an address such as 192.168.1.105.
```

```
shell-session
user@debian-thm:~$ sudo airmon-ng check kill

Killing these processes:

    PID Name
    598 wpa_supplicant
```

```
user@ip-10-48-129-52:~$ sudo airmon-ng check kill

Killing these processes:

    PID Name
    527 dhclient
    694 wpa_supplicant
   8383 avahi-daemon
   8386 avahi-daemon

```
#### Enabling Monitor Mode

Place `wlan0` into monitor mode:

```
user@ip-10-48-129-52:~$ sudo airmon-ng start wlan0

Found 2 processes that could cause trouble.
Kill them using 'airmon-ng check kill' before putting
the card in monitor mode, they will interfere by changing channels
and sometimes putting the interface back in managed mode

    PID Name
   8399 avahi-daemon
   8401 avahi-daemon

PHY	Interface	Driver		Chipset

phy2	wlan0		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211
		(mac80211 monitor mode vif enabled for [phy2]wlan0 on [phy2]wlan0mon)
		(mac80211 station mode vif disabled for [phy2]wlan0)
phy3	wlan1		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211
phy4	wlan2		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211
phy5	wlan3		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211
phy6	wlan4		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211
phy7	wlan5		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211
phy62	wlan60		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211
phy63	wlan61		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211
phy64	wlan62		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211
phy65	wlan63		mac80211_hwsim	Software simulator of 802.11 radio(s) for mac80211

```

- The Two indented lines beneath the wlan0 record the result
- A monitor interface named wlan0mon has been created and managed wlan0 has been disabled

Row below them are the simulated radios present on the machine which airmon-ng lists because it reports every radio on the system rather than only one/

From this point wlan0mon is the interface passed to scanning and attack tooling not wlan0.

```
Both changes can be confirmed by querying the interface directly. `iw` is the Linux utility for configuring and inspecting wireless devices, and its `dev` subcommand lists every wireless interface the kernel knows about together with the mode each one is in:

user@debian-thm:~$ sudo iw dev

phy#2
	Interface wlan0mon
		ifindex 73
		wdev 0x200000002
		addr 02:00:00:00:00:00
		type monitor
		channel 1 (2412 MHz), width: 20 MHz (no HT), center1: 2412 MHz
		txpower 20.00 dBm

```

The `type monitor` field confirms that the radio is receiving raw frames. An interface reporting `type managed` is still operating as a client, and captures taken from it will be empty.

# Scanning the Airwaves With airodump-ng
---

Airodump-ng is the enumeration component of aircrack-ng suite.
It resolves the raw frame stream into structured account of which networks are present.

#### Running airodump-ng

- Direct airodump-ng at the monitor interface.
- It hops across the 2.4 GHz band by default which is where the sweep starts and 5ghz networks are reached further down this task by locking to their channel.
- How a scan is normally takes on an engagement

```
==🟡Access Point list==
user@debian-thm:~$ sudo airodump-ng --band bg wlan0mon

 CH 11 ][ Elapsed: 48 s ][ 2026-07-04 14:32

 BSSID              PWR  Beacons    #Data, #/s  CH   MB   ENC CIPHER  AUTH ESSID

 F0:9F:C2:71:22:10  -30      120       45    0   6   54   OPN              Guest-WiFi
 F0:9F:C2:71:22:12  -34      118       12    0   6   54   WPA2 CCMP   PSK  Home-2G
 F0:9F:C2:71:22:11  -41       96        8    0   3   54   WEP  WEP         Home-Legacy
 F0:9F:C2:71:22:13  -38      102        3    0   8   54   WPA2 CCMP   PSK  Event-WiFi
 F0:9F:C2:6A:88:26  -36       88        0    0  11   54   OPN              <length:  9>
 F0:9F:C2:11:0A:24  -33      110        0    0  11   54e  WPA3 CCMP   SAE  Mgmt-WiFi
 F0:9F:C2:1A:CA:25  -35      108        2    0  11   54e  WPA3 CCMP   SAE  IT-Admin
 88:15:44:AA:3A:10  -67       40        0    0   3   54   WPA2 CCMP   PSK  MOVISTAR_JYG2
 88:15:44:78:8A:F3  -70       35        0    0   6   54   WPA2 CCMP   PSK  MiFibra-5-D6G3
 88:15:44:BF:99:A2  -72       28        0    0   9   54   WPA2 CCMP   PSK  vodafone7123
 88:15:44:BC:FA:C1  -69       33        0    0  11   54   WPA2 CCMP   PSK  WIFI-JUAN
 
 The F0:9F:C2:* rows are the access points within scope. The 88:15:44:* rows are neighbouring networks from surrounding buildings and are filtered out during analysis.
```

```
The --band bg option restricts the scan to the 2.4 GHz Wi-Fi band.

The letters represent two older Wi-Fi standards:
- b: IEEE 802.11b
- g: IEEE 802.11g
Both operate in the 2.4 GHz band.

Other common Wi-Fi modes include:
- 802.11a: 5 GHz
- 802.11n: 2.4 GHz and 5 GHz
- 802.11ac: 5 GHz
```

```
airodump-ng performs channel hopping within it, moving between channels several times per second and dwelling on each only briefly, which accounts for the continuously changing display and for the delay before a network appears.

 A scan should run for 30 to 60 seconds to allow several passes across every channel, and is stopped with Ctrl+C.
```

![[Pasted image 20261202001543.png]]


#### Decoding the columns


| Column  | Meaning                                                                                                                                         |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
|         |                                                                                                                                                 |
| BSSID   | The mac address idenfigying the access point wireless radio                                                                                     |
| PWR     | signal strenght closer to 0 is stronger  -30 adjacent -70 distant                                                                               |
| RXQ     | Receive Quality 100% = Excellent reception.<br>70% = Some frames may be missing.<br><br>0% = No successful reception measured in that interval. |
| Beacons | frames broadcast by this AP since the scan started. A steadily climbing count means a live, nearby AP.                                          |
| Data    | Number of captured data frames.                                                                                                                 |
```
Hidden network: <length: 9>

Example:
BSSID              ESSID
F0:9F:C2:6A:88:26  <length: 9>


Normally, the ESSID column displays the Wi-Fi name.

However, <length: 9> means the network name is hidden, and its length is 9 characters.

For example, the actual name might be HomeNet01.

Important: Hiding an SSID does not make a Wi-Fi network secure. Its existence and other identifying information can still be observed.
2. AUTH SAE means WPA3-Personal
Suppose Airodump-ng displays:
ESSID       ENC    CIPHER    AUTH
Mgmt-WiFi   WPA3   CCMP      SAE
IT-Admin    WPA3   CCMP      SAE


Let's understand SAE.

SAE = Simultaneous Authentication of Equals.

It is the authentication method used by WPA3-Personal.

It improves protection against offline password-guessing attacks compared with traditional WPA2-PSK authentication.
```
#### Reading the station

**Lower** section lists **stations**, meaning client devices, which disclose information that access points do not


```
 BSSID              ==🟡STATION==            PWR    Rate    Lost   Frames  Notes  Probes

 F0:9F:C2:71:22:10  80:18:44:BF:72:47  -41   0 - 1e     0      24
 F0:9F:C2:71:22:10  B0:72:BF:B0:78:48  -44   0 - 1      0      12
 F0:9F:C2:71:22:10  B0:72:BF:44:B0:49  -47   0 - 1      0       8
 F0:9F:C2:71:22:11  64:32:A8:56:32:56  -52   0 - 1      3      30
 F0:9F:C2:71:22:12  28:6C:07:6F:F9:43  -38   0 - 6e     0      72
 F0:9F:C2:71:22:12  28:6C:07:6F:F9:44  -41   0 - 6      0      35
 F0:9F:C2:1A:CA:25  10:F9:6F:AC:53:52  -38   0 - 6e     0      40
 (not associated)   B4:99:BA:6F:F9:45  -63   0 - 1      0       5             Office-WiFi,Jason
 (not associated)   78:C1:A7:BF:72:46  -66   0 - 1      0       4             Office-WiFi,Jason
```

The BSSID column identifies the access point each client is associated with. 
- Three devices are attached to Guest-WiFi
- two to the WPA2 network Home-2G
- one to the WEP network Home-Legacy and one to IT-Admin,

- These associated clients are the targets for the deauthentication and handshake-capture attacks in the Attacking Open and WPA2-PSK Networks room. 
- Rows marked `(not associated)` belong to clients connected to no network but still probing, with `Probes` recording the names each requests. 


```
shell-session
(not associated)   B4:99:BA:6F:F9:45  -63   0 - 1      0       5             Office-WiFi,Jason
 (not associated)   78:C1:A7:BF:72:46  -66   0 - 1      0       4             Office-WiFi,Jason
```


Both clients are asking for  Office wifi and Jason and neither name appearing the access point list.

That network is not present in the environment at all, and its existence is known only because a client continues to request it. 

This is the precondition for a rogue access point attack, in which an attacker creates an Office-WiFi network and the probing device associates with it directly.

The same reasoning applies to every other name that turns up under `Probes` without a matching access point, and each one is a network some device in range has been configured to trust.

```
Devices probe in bursts rather than continuosly so the probes column fills in gradually and a given name may take a minute or two to surface.
```

A stopped capture after 20 seconds shows probed names (rarely all of them) , and more than one name iwill eventually appear there without a matching access point.

Leave the scan running until the column stops growing .
```
our scanning tool has a Probes column.

As time passes, more Wi-Fi names may appear because devices send probe requests at different times.

Example:
0 seconds: Office-WiFi
20 seconds: Office-WiFi, Jason
40 seconds: Office-WiFi, Jason, University
60 seconds: No new names


When the column stops growing, you've probably captured most of the probes visible during that scan.
```

A station(client device laptop) that is associated(connected) with nothing probes(searches) across every channel so it reaches whichever sweep the radio happens to be running at the time and may appear in 5GHz scan.


# The 5 GHz Band


```
user@debian-thm:~$ sudo airodump-ng --band a -c 44 wlan0mon
 CH 44 ][ Elapsed: 42 s ][ 2026-07-04 14:35

 BSSID              PWR RXQ  Beacons    #Data, #/s  CH   MB   ENC CIPHER  AUTH ESSID

 F0:9F:C2:71:22:15  -37   0      439      141    3  44   54e  WPA2 ==🟢CCMP   MGT  CorpNet==
 F0:9F:C2:71:22:1A  -45   0      439       58    0  44   54e  WPA2 ==🟢CCMP   MGT  CorpNet==
 F0:9F:C2:71:22:17  -39   0      439      658    9  44   54e  WPA2 CCMP   MGT  CorpNet-Secure
 F0:9F:CB:3F:BC:27  -42   0      439       15    0  44   54   WPA2 CCMP   MGT  CorpNet-Legacy
 F0:9F:C2:71:22:16  -40   0      439      114    1  44   54e  WPA2 CCMP   MGT  Branch-Office
 F0:9F:C2:7A:33:28  -43   0      439      204    3  44   54e  WPA2 CCMP   MGT  Branch-Tablets
 F0:9F:C2:71:AF:2F  -38   0      439      994   15  44   54   WPA3 CCMP   OWE  FreeConnect

 BSSID              STATION            PWR    Rate    Lost   Frames  Notes  Probes

 F0:9F:C2:71:22:15  64:32:A8:07:6C:40  -44   54e-54e     0      185
 F0:9F:C2:71:22:1A  64:32:A8:BA:6C:41  -46    0 - 6e     0        2
 F0:9F:C2:71:22:17  64:32:A8:BC:53:51  -47   54e-54e     0      563  PMKID  open-wifi,home-WiFi,WiFi-Restaurant
 F0:9F:C2:71:22:17  64:32:A8:BA:18:42  -49   24e-54e     0       54  PMKID
 F0:9F:CB:3F:BC:27  64:32:A8:AD:AB:53  -48    6 - 6    120       63         CorpNet-Legacy
 F0:9F:C2:71:22:16  64:32:A8:AC:53:50  -45   54e-54e     0      110  PMKID  Branch-Office
 F0:9F:C2:7A:33:28  64:32:A8:A9:DE:55  -52   54e-54e     0      144  PMKID  Branch-Tablets
 F0:9F:C2:7A:33:28  64:32:A8:BD:64:54  -50   36e-54e     0       56  PMKID  Branch-Tablets
 F0:9F:C2:71:AF:2F  64:32:A8:FA:21:F4  -43    6e- 6e     0     4161         FreeConnect
```

Every row apart from FreeConnect reports AUTH MGT, the marker for enterprise 802.1X authentication, and none of them appeared during the 2.4 GHz sweep. 

The first two rows illustrate the BSSID and ESSID distinction from Task 2, with CorpNet appearing under both F0:9F:C2:71:22:15 and F0:9F:C2:71:22:1A.

#### Filtering by Channel and BSSID

```
user@debian-thm:~$ sudo airodump-ng -c 44 --bssid F0:9F:C2:71:22:15 -w corpnet-capture wlan0mon

-c 44 disables channel hopping and pins the radio to channel 44, which is required for any continuous capture of a single network, such as waiting to observe a WPA2 handshake. --bssid restricts the display to that one access point, and -w corpnet-capture writes the captured frames to a set of files sharing that prefix
```

#### ENC, CIPHER and AUTH at a Glance

The security columns determine which attacks are applicable to each network.

![[Pasted image 20261202013452.png]]


# Uncovering hidden networks
---

#### SSID Cloaking

An access point adverises its ESSID in every beacon frame
	- Some administrators configure it to omit that name on the assumption that a network which cannot be seen cannot be attacked 

Assumptions do not hold .Cloaking removes the name from the beacons and does nothing further. 

The access point still transmits on its channel and answers to its BSSID.
	Still advertising its security configuration.

#### How a Hidden Network Looks in airodump-ng

A cloaked access point still appears in a scan, with an empty ESSID field.

```
 F0:9F:C2:6A:88:26  -37      151        0    0  11   54   OPN              <length:  9>
 
Everything except the name is visible for F0:9F:C2:6A:88:26 on channel 11, down to the OPN value in its ENC field. 

In place of the name, <length: 9> records that airodump-ng received the SSID element with its text blank but its true length intact.
```

#### Two Ways to Reveal the Name

The passive approach takes the name from a client because a client that already knows the network will name it when reconnecting.
	- A deauthentication frame exploiting the unauthenticated management bahaviour forces a reconnct .
	- The clients probe request carried real ESSID in clear text for the monitor interface to capture

The active approach transmits directed probe requests containing candidate names and access point returns a probe response only when the candidate mataches the real ESSID.
	This constitutes an online dictionary attack against the network name.
	
```
No row in the STATION section of that sweep names F0:9F:C2:6A:88:26 as its access point, so this network has no associated clients to take the name from, which eliminates the passive approach and leaves the active one.
```

#### Revealing the SSID With mdk4

mdk4 is a wifi frame injection tool kit whose probing mode p implements and active attack.

Lock the monitor interface to the targets channel first!!!!!!

```
Then probe the hidden BSSID with a wordlist of candidate names, pre-placed at /home/user/wordlists/ssid-names.txt.
- p selects probing mode
- -t identifies the target BSSID 
- -f supplies the wordlist
```


```
user@debian-thm:~$ sudo iw dev wlan0mon set channel 11


user@debian-thm:~$ sudo mdk4 wlan0mon p -t F0:9F:C2:6A:88:26 -f /home/user/wordlists/ssid-names.txt


Waiting for a beacon frame from target to get its SSID length.
SSID length is 9
==🟡Trying SSID: Employees==
Packets sent:      1 - Speed:    1 packets/sec
Probe Response from target AP with SSID Staff-Net

Job's done, have a nice day :)
```


mdk4 read the SSID length from a beacon as 9 then tests only the nine character candidates and skip remainder.

![[Pasted image 20261202021826.png]]


A hidden SSID is not a security control. The name was withheld from the beacons, the length was disclosed regardless, no client existed for the configuration to protect, and a short wordlist completed the recovery. Hidden networks are treated exactly as visible ones are.

# Joining the Network You Uncovered

```
The name was the only thing this access point withheld.

Everything else was reported in plain view, and the `ENC` column read `OPN`, meaning no passphrase stands in the way and nothing further needs breaking. 

Recovering the name was the whole of the work.
```
### **How does a client find Wi-Fi?**

Normally, a client listens for beacon frames.
- The access point sends beacons.
- Beacons advertise the network name (SSID).
- The client discovers the network.

But a hidden network doesn't include its name in its beacons.

So how does the client find it?

### **2.** `scan_ssid=1`

This setting tells the client to actively search for the hidden network by name.

Instead of waiting for the access point to announce itself, the client sends a **directed probe request**.

Example:

```
Client: Is Office-WiFi available?
AP: Yes, I'm here.
```

This is why SSID cloaking doesn't provide real security: the network name can still be exposed through client communications.

### **3. What is wpa_supplicant?**

`wpa_supplicant` is software running on the client that manages Wi-Fi connections.

It handles:

- Finding networks.
- Associating with access points.
- Authentication.
- Security key negotiation.

-c	 ==> Specifies the configuration file.
-i	==> Specifies the wireless interface.
-B ==>	Runs the process in the background.

```
user@debian-thm:~$ cat > staff.conf <<EOF
network={
    ssid="Staff-Net"
    scan_ssid=1
    key_mgmt=NONE
}
EOF
user@debian-thm:~$ sudo wpa_supplicant -B -i wlan1 -c staff.conf
Successfully initialized wpa_supplicant
user@debian-thm:~$ sudo iw dev wlan1 link
Connected to f0:9f:c2:6a:88:26 (on wlan1)
	SSID: Staff-Net
	freq: 2462
	RX: 2672 bytes (62 packets)
	TX: 122 bytes (2 packets)
	signal: -30 dBm
	tx bitrate: 48.0 MBit/s

	bss flags:	short-slot-time
	dtim period:	2
	beacon int:	100
```

Successfully initialized wpa_supplicant reports only that the daemon started, not that it joined anything, so the association is confirmed with iw rather than taken from that line.

Note the interface. wlan0mon is in monitor mode and cannot associate with anything, so the connection is made on wlan1, a second radio still in managed mode. Request an address:

```
ser@debian-thm:~$ sudo dhclient -v wlan1
Internet Systems Consortium DHCP Client 4.4.3-P1
Copyright 2004-2022 Internet Systems Consortium.
All rights reserved.
For info, please visit https://www.isc.org/software/dhcp/

Listening on LPF/wlan1/02:00:00:00:01:00
Sending on   LPF/wlan1/02:00:00:00:01:00
Sending on   Socket/fallback
DHCPDISCOVER on wlan1 to 255.255.255.255 port 67 interval 6
DHCPOFFER of 192.168.16.23 from 192.168.16.1
DHCPREQUEST for 192.168.16.23 on wlan1 to 255.255.255.255 port 67
DHCPACK of 192.168.16.23 from 192.168.16.1
bound to 192.168.16.23 -- renewal in 40722 second
```

The host part of that address differs between runs, since it comes from a pool. Constant are the subnet and its gateway at .1, which serves the router configuration panel, and the panel still carries the manufacturer default credentials. The login and retrieval script with curl are:

```
user@ip-10-48-129-52:~$ curl -s -c cookies.txt -d "Username=admin&Password=admin&Submit=Submit" http://192.168.16.1/login.php -o /dev/null
user@ip-10-48-129-52:~$ curl -s -b cookies.txt http://192.168.16.1/index.php
<!DOCTYPE html>
<html>
<head>
    <title>WiFi Router Configuration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<script src="script.js"></script>

<div class="content">

Welcome admin<br><br>Flag: <button onclick="copyFlagToClipboard('THM{0e6521916c3adf08e5b6830f6675351e4eebec92}')">THM{0e6521916c3adf08e5b6830f6675351e4eebec92}</button><br><br>user@ip-10-48-129-52:~$ 

```

# Organising Your Recon
---

### Saving Captures to Disk


The -w flag instructs airodump-ng to write everything it receives to a set of files named after a given prefix.  

 A capture meant for a later attack is locked to one channel so the radio stops hopping and stays on the target, and usually narrowed to a single BSSID as well, though omitting the BSSID filter simply records every access point on that channel instead

```
user@debian-thm:~$ sudo airodump-ng --bssid F0:9F:C2:71:22:12 -c 6 -w home2g wlan0mon
```

```

BSSID, First time seen, Last time seen, channel, Speed, Privacy, Cipher, Authentication, Power, # beacons, # IV, LAN IP, ID-length, ESSID, Key
F0:9F:C2:71:22:12, 2026-12-02 02:03:39, 2026-12-02 02:09:28,  6,  54, WPA2, CCMP TKIP, PSK, -28,     3412,     2088,   0.  0.  0.  0,   7, Home-2G, 

Station MAC, First time seen, Last time seen, Power, # packets, BSSID, Probed ESSIDs
28:6C:07:6F:F9:43, 2026-12-02 02:03:40, 2026-12-02 02:09:28, -29,     2029, F0:9F:C2:71:22:12,
28:6C:07:6F:F9:44, 2026-12-02 02:04:00, 2026-12-02 02:09:26, -29,       41, F0:9F:C2:71:22:12,

```

### The Files Produced by a Capture

A capture started with -w does not write a single file but a set of them, each recording the same session in a different form.

```
user@debian-thm:~$ ls
home2g-01.cap  home2g-01.csv  home2g-01.kismet.csv  home2g-01.kismet.netxml  home2g-01.log.csv

```

![[Pasted image 20261202030705.png]]

Where only the summary is required, airodump-ng can be restricted to CSV output:

```
user@debian-thm:~$ sudo airodump-ng --output-format csv --bssid F0:9F:C2:71:22:12 -c 6 -w home2g wlan0mon
```

--output-format restricts what is written to disk. Left alone, airodump-ng writes a packet capture, two Kismet files and a rolling log alongside the summary, so naming csv keeps the one file that can be read and sorted directly and leaves the rest uncreated.

