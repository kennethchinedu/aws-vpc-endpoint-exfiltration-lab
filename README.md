# AWS VPC Endpoint Exfiltration Lab

> No internet doesn't mean no way out.

<!-- TODO (Ken): one-paragraph story: private subnet, no NAT, data still leaves through the S3 gateway endpoint. -->

## Warning
Run this only in AWS accounts you own. It creates real resources that cost money. Tear it down when you're done.

## Architecture
<!-- TODO: diagram in images/ -->

## What you need
<!-- TODO: two AWS accounts (victim + attacker), Terraform version, AWS CLI, SSM Session Manager plugin -->

## Cost
<!-- TODO: estimate after your first run -->

## Run the lab
1. Deploy the attacker bucket (`terraform/attacker`)
2. Deploy the victim environment (`terraform/victim`)
3. The attack (`scripts/`)
4. Stop it: the data perimeter endpoint policy (`policies/`)
5. Catch it (`docs/detection.md`)
6. Prove it

## Teardown
<!-- TODO -->

## Further reading
<!-- TODO: AWS data perimeter guidance, VPC endpoint policies, CloudTrail network activity events -->

---
Part of **The Attacker's View** by Kenneth Chinedu: how attackers think, how to stop them. https://ken.hexng.com
