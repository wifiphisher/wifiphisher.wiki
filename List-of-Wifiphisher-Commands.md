* [Options](#options)
 * [Maximum](#-m-option)
 * [Noupdate](#-n-option)
 * [Timeinterval](#-t-option)
 * [Packets](#-p-option)
 * [Directed Only](#-d-option)
 * [Access Point](#-a-option)
 * [Jamming Interface](#-ji-option)
 * [Access point Interface](#-ai-option)

## Options
You can use additional command line options to enhance Wifiphisher. These can be appended to the command line:
```bash
$ python wifiphisher.py <option>
```
### ```-m``` Option
With the ```-m``` option you can choose the maximum number of clients to deauth. The list of clients will be emptied and repopulated after hitting the limit. For example, if we execute wifiphisher with the following command
```bash
$ python wifiphisher.py -m 5
```
This will force wifiphisher to set the maximum number of clients to deauth to 5.
### ```-n``` Option
With the ```-n``` option you can choose not to clear the deauth list when the maximum number of client/AP combos is reached. This option must be used in conjunction with ```-m```. For example, if we execute wifiphisher with the following command
```bash
$ python wifiphisher.py -m 5 -n
```
This will force wifiphisher to ignore the ```-m``` command and not clear the deauth list.
### ```-t``` Option
###### Default: As fast as possible.
With the ```-t``` option you can choose the time interval between packets being sent. For example, if we execute wifiphisher with the following command
```bash
$ python wifiphisher.py -t 0.001
```
This will force wifiphisher to send a packet every ```0.001``` seconds.
### ```-p``` Option
###### Default: 1
With the ```-p``` option you can choose the number of packets to send in each deauth burst. For example, if we execute wifiphisher with the following command
```bash
$ python wifiphisher.py -p 2
```
This will force wifiphisher to send 2 deauth packets to the client, and 2 deauth packets to the AP.
### ```-d``` Option
With the ```-d``` option you can skip sending the deauthentication packets to the broadcast address of the access points, and only send them to client/AP pairs. For example, if we execute wifiphisher with the following command
```bash
$ python wifiphisher.py -d
```
This will force wifiphisher to skip sending the deauthentication packets to the broadcast address of the access point.
### ```-a``` Option
With the ```-a``` option you can enter the MAC address of a specific access point to target instead of choosing one interactively. For example, if we execute wifiphisher with the following command
```bash
$ python wifiphisher.py -a 01-23-45-67-89-AB
```
This will force wifiphisher to target the access point with the MAC address of ```01-23-45-67-89-AB```. You can use this option to target hidden access points.
### ```-jI``` Option
###### Default: Most powerful interface
With the ```-a``` option you can manually choose the interface for jamming to be used by wifiphisher instead of wifiphisher automatically choosing one. For example, if we execute wifiphisher with the following command
```bash
$ python wifiphisher.py -jI wlan0
```
This will force wifiphisher to use ```wlan0``` as the jamming interface.
### ```-aI``` Option
###### Default: Second most powerful interface
With the ```-aI``` option you can manually choose the interface to create the fake AP. For example, if we execute wifiphisher with the following command
```bash
$ python wifiphisher.py -aI wlan0
```
This will force wifiphisher to create the fake AP using the ```wlan0``` interface.