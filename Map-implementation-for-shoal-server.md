After updated beaver to otter, the following mentioned vm no longer exists, but there is an image in otter called rc-shoal, which is the snapshot of this vm, could use it to boot a new one.  

The map implementation for shoal-server is in the vm 206.12.154.123, could connect to the vm using the shared key (note: ssh is open on port 2200 for the world, port 22 only from within our two subnets.). The web demo could be found [here](http://206.12.154.123:9000/squids/longitude=-123&latitude=49).  
  
Features:   
- The Longitude and Latitude in the web link http://206.12.154.123:9000/squids/longitude=-123&latitude=49 would represent the geoip location of the requester, which is displayed as the red diamond in the left map  
- The blue diamonds are the squid servers found  
- The table on the left-hand side lists the info for each squid, and table columns are sortable  
  
Tools:  
- web: this implementation is using [bottle](https://bottlepy.org/docs/dev/), different from our current web.py. The code is in the NewShoal/html/ folder, to start the web server, run `cd /home/centos/NewShoal/html` and `/usr/bin/nohup ./disp_shoal_003.py &`  
- map: [openlayers](https://openlayers.org/), this implementation is not using its latest api, so later on we might want to update it to use the latest one   
  
Improvements (random order):  
- The code is now hosted on cloudflare, no need to host it ourselves (openlayers - but might be a newer version with slightly different API. There was a reason why we stuck with this version, the example probably didn't work with the new API)  
- Need to get dynamic updates - currently it asks shoal for a static list at the beginning and never updates; If the squid list is dynamic, will the map also be redraw everytime  
- Get the requesters geoip working again, maybe could automate this via the geoip interface  
- Filters for servers, and a stop updating button to control the order change constantly or not  
- If we css the whole page, users could define their own look or not  



