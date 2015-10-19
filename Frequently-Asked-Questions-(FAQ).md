# FAQ (WIP)

* [Is my wireless card compatible with wifiphisher?](#q1)
* [What are some effective wireless adapters for using wifiphisher?](#q2)
* [I have no success using the tool / Nobody is connecting to the rogue AP. What am I doing wrong?](#q3)

### Is my wireless card compatible with wifiphisher? <a name="q1"></a>

In general, there are three things your wireless adapter needs to provide at minimum:

* Monitor mode.  We need to be to able to see all the wireless management frames passing through the air.
* Packet injection. This enables us to construct DEAUTH frames that appear as if they are part of the normal communication stream.
* GNU/Linux compatibility. The adapter needs to have drivers for GNU/Linux.

***

### What are some effective wireless adapters for using wifiphisher? <a name="q2"></a>

I strongly recommend <a href="http://www.amazon.com/gp/product/B003YI4HRM/?tag=won00-20">Alfa AWUS036H</a> for WiFi hacking.

For a more detailed answer, I propose checking this <a href="http://www.aircrack-ng.org/doku.php?id=faq&DokuWiki=5c93d34f1948b90755b958f06a7f4b52#what_is_the_best_wireless_card_to_buy">answer from aircrack-ng's wiki</a>. Same things apply to wifiphisher.

***

### I have no success using the tool / Nobody is connecting to the rogue AP. What am I doing wrong? <a name="q3"></a>

The main success factors for the tool are the following:

* Victim’s network manager. How will the network manager react to Evil Twin attack? Will it reconnect automatically or prompt a warning?
* Effectiveness of jamming. This depends on the power of the wireless card and the distance to the victim.
* Awareness of the victim. If the victim is informed about phishing techniques, the attack will most likely fail.

You can try a more effective card or moving closer the victim, but as long the attack involves social engineering, there's no real guarantee for the success of the tool.
