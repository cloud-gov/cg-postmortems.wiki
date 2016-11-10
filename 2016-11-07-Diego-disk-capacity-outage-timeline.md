# What happened?

21:46 EST - In the course of deploying the dotnet-core buildpack, Diego noticed that Consul was failing. Investigating, Diego noted that Consul said a node was failing. Diego manually ran the command to have the node rejoin the cluster, and saw both an error about joining, and an out-of-disk message. Diego then realized that this meant the Diego backend was out of disk generally. Diego asked if anyone was around in Slack to help him with Consul.

??:?? - Diego noticed an alert that two hosted sites were offline, indicating there was a customer-facing impact.

21:58 EST - Diego posted on StatusPage:
> Identified
> We have identified server issues that have been impacting sites hosted in the GovCloud region, we are working on fixing it asap.

22:07 EST - Diego made a pull request to deploy more Diego nodes.

22:54 EST - Diego made a change to have the Diego nodes use increased disk. He also added additional ephemeral disk for all the nodes. Deployment took a long time: There was a new stemcell and a new Diego version. The deployed nodes came up with half as much disk as expected. Diego brought them up with 100G each just to ensure there was enough.

23:33 EST - Diego posted on StatusPage:
> Monitoring
> After updating the configuration that was causing these issues we identified that some sites might have experienced up to 3 minutes of down time. We will monitor the situation and keep you updated.

01:02 EST - Diego posted on StatusPage:
> Resolved
> This incident has been resolved.

# Observations

* Was there any alert? Yes, there was an alert from New Relic. It wasn't noticed in time to prevent the outage.
* A deluge of alerts in PagerDuty, New Relic Server, and New Relic application **may** have included notice.

# Why did this happen?
- Alerts didn't gather enough attention.
  - Too much volume with a lot of false positives
    - Alerts were added in a hurry to comply
    - Alerts are not tuned to avoid false positives
      - No time
        - We are allowed to have alerts in prod without tuning them
  - Not everyone is signed up
    - New team members are added to PagerDuty but not to the notification groups
  - Alert happened after ET close
    - We don't have an oncall schedule
    - The main coverage is during ET hours
  - Alerts only come through email
    - People don't install the PagerDuty or New Relic app on their phone
    - We stopped PagerDuty SMS because of volume
  - Staging alerts look just like production alerts
    - Because we never splitted the notification groups up
  - Synthetics alerts only go to Diego
    - Because Diego set it up for himself

# What to do next
- Tune alerts
- Make sure that onboarding guide has adding users to both PagerDuty and PagerDuty notification group
- Set up oncall schedule for business hours
  - If its a false positive, tune the alert or file issue
  - If its an actual incident, fix the issue or work with the team to fix it
- Monitor more URLs (including internal apps) in synthetics and add `cloud-gov-support@gsa.gov` to the alerts
- Change the notification group for staging