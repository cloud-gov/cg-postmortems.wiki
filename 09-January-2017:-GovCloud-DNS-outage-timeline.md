2017/01/09 14:42 EST - When updating the certificates on the BOSH directors in GovCloud to work with the new, stricter bosh v2 cli Master BOSH failed to deploy correctly due to a misconfiguration.

2017/01/09 14:59 EST - Joshua Carp notices elevated error rates in GovCloud raises the problem in #cloud-gov-atlas and beings investigating.

2017/01/09 15:15 EST - It is determined that with Master BOSH not running Diego DNS is unable to function affecting all applications hosted on Diego cells

2017/01/09 15:48 EST - Master BOSH was successfully redeployed and the DNS issue resolved itself confirming the team's hypothesis. The team made configuration changes to Diego to address the problem

2017/01/09 17:19 EST - Another Master BOSH update was trigged and monitoring immediately detected problems with the platform.  After the update completed DNS returned to normal.  No further action was taken by the team.