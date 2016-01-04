* [Hardware](#hardware)
 * [Wireless Adapters](#wireless-adapters)
* [Software](#software)
 * [Python2](#python2)
 * [Scapy](#scapy)

## Hardware
#### Wireless Adapters
In order to run wifiphisher you must have two wireless adapters. One of them must have ```monitor``` mode and the other one must have ```AP``` mode. Please see FAQ on [effective cards](https://github.com/blackHatMonkey/wifiphisher/wiki/Frequently-Asked-Questions-(FAQ)#what-are-some-effective-wireless-adapters-for-using-wifiphisher-).
## Software
Here is the list of required software to run wifiphisher:
#### Python2
Python2 is pre-installed on almost all linux distributions and therefore it is likely it is already installed on your system. You can check by using the fallowing commands
```bash
python --version
```
or alternativly you can use
```bash
python2
```
If the output was ```Python 2.7```
then python2 is installed otherwise you can install it by executing
```bash
sudo apt-get install python2.7
```
#### Scapy
Scapy is a python module which must be present for wifiphisher to run. You can install it by executing the fallowing command
```bash
sudo apt-get install python-scapy
```