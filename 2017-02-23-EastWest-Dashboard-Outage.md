2017/02/23 1:30 PM EST Navigators identified a significant outage with the
dashboard. Users would see message “502 Bad Gateway: Registered endpoint failed
to handle the request.” when trying to access the dashboard in the EW
environment.

2017/02/23 2:08 PM EST Aaron reported that https://dashboard.cloud.gov/ was down
because Redis was unavailable.

2017/02/23 2:10 PM EST Roger and Josh logged into the container in the docker
swarm deployment to begin troubleshooting the issue. They noticed that there was
an Elasticsearch container at >100% memory and CPU usage.

2017/02/23 3:00 PM EST Roger and Josh tracked down the rouge Elasticsearch
container to a C2 development app no longer in use.

2017/02/23 3:15 PM EST Roger and Josh stopped the container user `docker stop
$container_id`

2017/02/23 3:30 PM EST Redis and https://dashboard.cloud.gov/ all came back up.

2017/02/23 3:40 PM EST Roger verified with the #cloud-gov-migration team that C2
could be safely deleted. The Elasticsearch service that was stopped was unbound
and deleted from Cloud Foundry

2017/02/24 2:42 PM EST James deleted the organization `cap` from Cloud Foundry
