1.  Install the last version of Proxmox.

2.   Create 3 VMs (the architecture is presented on pages 8-9 of the paper - https://www.caida.org/catalog/papers/2018_system_for_profiling_ixps/system_for_profiling_ixps.pdf) 

     * 1 VM for computation (BACKEND) => you can dump the files corresponding to that VM from the github repo
     * 1 VM for front-end  (FRONTEND)=> you can dump the files corresponding to that VM from the github repo
     * 1 VM for monitoring => you can set up munin on it or decide whether you wish to reuse the existing VM.

BACKEND.   
There should be one script/function that stores the route collectors in the DBs first; that script/function might be at the beginning of the scripts in the folder step2 or in step2. 

1. start downloading the RIRs and Routeviews data from the years 2000s to now and in parallel from now on (these are 2 scripts per type of route collector i.e. 4 scripts in total likely in the folder step2) -- 
- headsup: you might need to install some packages and I guess you know them since you play with those scripts. 

# Route collectors previously considered: 
You will see the list of RVs and PCH that we previously selected in the paper. There might be new ones: likely the PCH or RV collectors that were deployed from 2017 up to now.  But for the RVs you need to make sure that peers do not share all their routing tables like at JINX; they should only share their local routes. You can add all the new PCH collectors in Africa.


FRONTEND.
You need to download folder corresponding to the front end VM and send put it in the /var/www as explained above. I will then suggest that you help with the data download while Taveesh can focus on the configs for the computation scripts.
