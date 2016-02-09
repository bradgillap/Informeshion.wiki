#Mesh Research

##olsrd
Attempting to figure out the right fit of mesh technology has been no easy task. I've been reading documents translated from various languages and research papers to try and figure out the best fit. One of the best research papers I came across was this one on olsrd which is where I see this going. It resides in the apt repository already and seems to have documentation.

https://www.google.ca/url?sa=t&rct=j&q=&esrc=s&source=web&cd=8&cad=rja&uact=8&ved=0ahUKEwjX2vHHqufKAhWD_R4KHU3CAbcQFghSMAc&url=http%3A%2F%2Fwww.arpnjournals.com%2Fjeas%2Fresearch_papers%2Frp_2015%2Fjeas_0215_1577.pdf&usg=AFQjCNFfIB7LJIVomnafpoT3wn5zd6NL_g&sig2=kQPi1lUj-I1AIPdVVhESOA

According to the research paper, OSLR will self heal access points and ignore link quality which is just fine for this project. 

### olsrd Frame
https://upload.wikimedia.org/wikipedia/commons/b/bb/Olsr-hello-packet.png
### olsrd Model
https://en.wikipedia.org/wiki/File:Olsr-overview.pdf

##BATMAN
The batman project looks interesting but requires a kernel module on raspbian and a lot of the documentation to make it work. The documentation available is from over three years ago. There are some devs out there having success with it but it's pretty messy still. The installer would have to recompile the kernel to add the proper modules. This would lead to  possibly hours of install time and the benefits are not easily measured. 