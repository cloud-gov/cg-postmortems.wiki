**ALL TIMES IN EDT**

### Apr 18 ###
* 0930 Configuration files are merged from staging and production rollout is started
* 1000 Consul fails to deploy, Adam and Steve investigate
* 1010 It is found that Consul is failing to establish a leader among it's peers
* 1100 After reviewing each nodes configuration, node Z0 does not have the correct confab.json
* 1120 Configuration drift is remediated
* 1130 Redeploy is triggered with correct config, and consul comes up correctly
* 1140 Users cannot redeploy as other components now require consul, however cannot communicate with it due to Consul encryption being enabled
