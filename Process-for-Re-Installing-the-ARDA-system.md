1.  Install the last version of Proxmox.

2.   Create 3 VMs (the architecture is presented on pages 8-9 of the paper - [1]https://www.caida.org/catalog/papers/2018_system_for_profiling_ixps/system_for_profiling_ixps.pdf) 

     * 1 VM for computation (BACKEND) => you can dump the files corresponding to that VM from the github repo
     * 1 VM for front-end  (FRONTEND)=> you can dump the files corresponding to that VM from the github repo
     * 1 VM for monitoring => you can set up munin on it or decide whether you wish to reuse the existing VM.

## BACKEND.
   
There should be one script/function that stores the route collectors in the DBs first; that script/function might be at the beginning of the scripts in the folder step2 or in step2. 

3. start downloading the RIRs and Routeviews data from the years 2000s to now and in parallel from now on (these are 2 scripts per type of route collector i.e. 4 scripts in total likely in the folder step2) -- 
- headsup: you might need to install some packages and I guess you know them since you play with those scripts. 

##### Route collectors previously considered: 
The list of RVs and PCH collectors selected as of 2017 is available in  Table 1 of [1]. There will likely be new collectors to add to the list i.e. new PCH or RV collectors that were deployed from 2017 up to now. For RVs, you however need to make sure that peers do not share all their routing tables like at JINX RVs does; they should only share the local routes of their peers. As for PCH route-collectors, you can add all the new ones.


## FRONTEND.

3. You need to download folder corresponding to the front end VM and send put it in the /var/www as explained above. I will then suggest that you help with the data download while Taveesh can focus on the configs for the computation scripts.
