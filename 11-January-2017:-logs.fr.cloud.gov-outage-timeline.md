# What happened?

2017/01/10 19:27 EST - During routine maintenance, the deploy-logsearch/deploy-logsearch-production job was started in concourse by Chris Nelson.  While the job indicated it ran successfully, it caused the elastic search cluster to fail. The deploy-logsearch/smoke-tests-production job failed as it should have indicating a problem with the cluster.

2017/01/10 21:27 EST - Chris Nelson checked Riemann alerts and verified that no alerts had been raised for logsearch production and ended his work day.

2017/01/11 10:30 EST - Chris Nelson resumed work and started the deploy-logsearch/smoke-tests-production job again to validate the failure from the night before was a false positive, as no Riemann alerts had been raised over night. The job failed again indicating a problem with the cluster.

2017/01/11 11:00 EST - When analyzing logs from the elastic search master Chris Nelson found errors indicating that the master was out of memory.  This problem was raised in #cloud-gov-atlas and a determination was made to bump up the instance size of the master to double available memory.  

2017/01/11 11:20 EST - Joshua Carp identified the problem with Riemann not alerting for this failure and [opened an issue](https://github.com/riemann/riemann-tools/issues/166) with the upstream component.

2017/01/11 13:00 EST - Doubling the available memory did not solve the problem with out of memory errors continuing to occur.  The instance size was bumped again to quadruple the available memory.

2017/01/11 13:24 EST - An incident was opened on statuspage.io by Chris Nelson

2017/01/11 15:04 EST - The cluster recovered to a healthy state, but Chris Nelson observed no new logs were being added to the elastic search index.

2017/01/11 15:55 EST - Chris Nelson and Joshua Carp paired to diagnose the issue and determined that the redis queue was full and no longer accepting new log data as the parsers did not successfully restart ingesting data from redis once the cluster returned to a healthy state.

2017/01/11 16:00 EST - Joshua Carp used bosh to recreate both parsers which resolved the outage.

2017/01/11 16:45 EST - Statuspage incident was closed after the redis queue was fully consumed and new logs were being indexed.

# Observations

Smoke tests correctly reported a problem with logsearch, but riemann did not alert providing conflicting information to operators.

No alerts exist to warm us when the redis queue is approaching full.

# Why did this happen?

# What to do next
