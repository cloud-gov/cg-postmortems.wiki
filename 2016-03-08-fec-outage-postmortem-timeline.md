ALL TIMES IN PST

Card from trello: https://trello.com/c/qYwxfy1v/223-set-outbound-rules-on-aws-security-groups

### 8 March ###
* Security groups change was deployed in the morning 12:28pm (presumably eastern)
* 1048 Josh Carp appears on #cloud-gov-support "hi @here: it looks like the fec apps in all of our spaces started throwing 502s on every request not long ago, but afaik nobody pushed code, changed configs, etc. has anything changed recently on cloud.gov that might be related?" https://18f.slack.com/archives/cloud-gov-support/p1457462910000937
* 1057 Diego pushes a change to security groups that restores service to beta.fec.gov
* 1106 Peter Karman appears on the channel to report alpha.my.usa.gov is also unavailable https://18f.slack.com/archives/cloud-gov-support/p1457464001001006
* 1109 Yoz Grahame reports service is restored https://18f.slack.com/archives/cloud-gov-support/p1457464187001015
* 1218 Josh Carp reports that connections to a database outside of the cloud.gov network is not responding https://18f.slack.com/archives/cloud-gov-support/p1457468288001084
* 1238 Adam adds outbound 5432 to security group to fix https://18f.slack.com/archives/cloud-gov-support/p1457469485001114

### 9 March ###
* 0748 Peter Karman reports that sending to Mandrill email services is not working https://18f.slack.com/archives/cloud-gov-support/p1457538520001203
* 0753 Diego fixes by adding port to outbound security group https://18f.slack.com/archives/cloud-gov-support/p1457538799001212
* 0755 Previous change to security group disrupted API and runner communication, causing all cloud.gov applications to be unavailable (seen in ScreenHero between Diego, Steve, Adam)
* 0800 Security group rolled back completely to allow all traffic https://18f.slack.com/archives/cloud-gov-support/p1457539249001218