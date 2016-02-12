# Links
Just a collection of links to help with development for now.

* https://wiki.debian.org/HowTo/ChangeHostname
* https://wireless.wiki.kernel.org/en/users/documentation/hostapd#wireless_interface
* https://en.wikibooks.org/wiki/Bash_Shell_Scripting/Whiptail
* http://manpages.ubuntu.com/manpages/wily/man1/whiptail.1.html
* https://wiki.debian.org/HowTo/dnsmasq
* https://wiki.debian.org/FreedomBox
* https://unhosted.org/
* http://mysqltuner.com/
* http://battlemesh.org/
* http://www.makeuseof.com/tag/extend-life-raspberry-pis-sd-card/
* http://www.olsr.org/mediawiki/index.php/OLSR_network_deployments
* https://www.raspbian.org/RaspberryPiSDPerformance
* https://www.howtoforge.com/tutorial/installing-lighttpd-with-php-fpm-and-mysql-on-ubuntu-15-04/

# TODO

##Pushing mobile limits.

We should be offering some sort instant messaging app for android and iphone. I'm pretty sure hackmods still has an app store license. I may make him dust off his mac.Webpage messaging is nice but it would be pretty cool to offer device specific apps to keep the conversation going. Maybe it could be linked with mariadb or a lighter version of sql to keep the people on the webpage involved in the conversation as well. Just so long as the mobile apps aren't wrappers.

A list of chat services supported by debian.
https://wiki.debian.org/InstantMessaging

## Performance

Looks like lighthttpd is still the fastest thing going. Dnsmasq combines a dhcp server with dns and has a low footprint. There was no option for dig or nslookup in the default raspbian OS so I had to add it to the script. 

## Wireless
Going to use dnsmasq to handle IP and DCHP. OLSR to handle the meshing but I haven't quite got that part figured out yet. Each node will have to have a static IP until a better method is available. Maybe that's something we can also configure from the web interface. I don't see why not. SED is a wonderful thing. 

## A.P Monitoring
The server should have some sort of passive network monitoring easy to output to an lcd screen through GPIO pins. Maybe a guestimate on how close A.P's are so the user can take a quick glance and get a better position. 

## Database
After reviewing postgresql, mysql, mariadb, and percona. It is my opinion _(bradgillap)_ that mysql would be the most beneficial and here's why. Mysql can be setup to have a very small memory footprint. It is faster to serve pages. Postgresql is great for adhering to standards and offering more security. Flexibility is important to this project in this phase though and holding on to as much performance as we can on these small devices. 