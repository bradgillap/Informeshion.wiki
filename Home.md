# Links
Just a collection of links to help with development for now.

* https://wiki.debian.org/HowTo/ChangeHostname
* https://wireless.wiki.kernel.org/en/users/documentation/hostapd#wireless_interface
* https://en.wikibooks.org/wiki/Bash_Shell_Scripting/Whiptail
* http://manpages.ubuntu.com/manpages/wily/man1/whiptail.1.html
* https://wiki.debian.org/HowTo/dnsmasq
* https://wiki.debian.org/FreedomBox

# TODO

## Wireless
The hostAPD is going to have to be set to a static channel for the mesh stuff to work which means we are going to need some sort of default. Probably channel 11 and we'll need to add it to the configuration script. Maybe we can get the nodes to cycle channels looking for a particular SSID and matching it or authenticating somehow. We'll start with a static channel for stage 1 and leave that in as a possible improvement for the later stages I think.


## A.P Monitoring
The server should have some sort of passive network monitoring easy to output to an lcd screen through GPIO pins. Maybe a guestimate on how close A.P's are so the user can take a quick glance and get a better position. 