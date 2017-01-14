# What happened?

2017/01/13 16:43 EST - After repairing the _staging_ logsearch cluster Chris Nelson started the Concourse staging deployment to ensure the deployment pipeline was still functioning.  It finished deploying successfully, and as configured automatically triggered a corresponding update to the production cluster.

2017/01/13 17:47 EST - Production smoke tests failed after the production deployment indicating a problem with the cluster.

2017/01/13 17:49 EST - Joshua Carp and Steven Harms responded to the notification of failing Smoke tests and determined that the cluster was in an ok state just taking a long time reallocating shards.

2017/01/13 18:06 EST - Joshua Carp and Steven Harms decided to increase the number of elastic search master nodes and data nodes and started a Concourse deployment to implement this change.

2017/01/13 18:59 EST - The deployment completed and the cluster began master election and shard reallocation

2017/01/13 19:59 EST - A statuspage incident was opened.

2017/01/13 23:27 EST - The reallocation completed, and the team begin monitoring the redis queue to ensure the backlog stored while the cluster was updating was successfully indexed. The queue sized was observed to not be shrinking and the parsers were recreated.

2017/01/14 00:09 EST - master/0 ran out of available memory and left the cluster.  This triggered another master election which triggered the recovery process to begin again. The team decided to let the process finish.

2017/01/14 03:32 EST - The cluster state finished allocating for a second time, but for the second time master/0 left the cluster due to lack of memory which triggered the recovery process when a new master was elected. master/0 was recreated using bosh and the recovery process continued to run

(estimate) 2017/01/14 08:30 EST - The recovery process completed and the queue began to drain successfully

2017/01/14 09:30 EST - The recovery process completed and Chris Nelson verified logs were flowing successfully into the cluster, and that no log data was lost

2017/01/14 09:44 EST - The statuspage incident was closed.

# Observations

# Why did this happen?

# What to do next
