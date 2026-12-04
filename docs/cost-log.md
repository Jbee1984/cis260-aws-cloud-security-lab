# Cost log

Budget: **$50** Learner Lab credit · internal ceiling **$30** · reserve **$20**.
The Learner Lab cost display can lag, so each session records both an estimate and the displayed figure.

## Hourly costs of what is running (us-east-1, approximate on-demand prices)

| Resource | Rate | Notes |
|---|---|---|
| EC2 t3.micro | $0.0104/hour | Only while running |
| Public IPv4 address | $0.005/hour | Only while the instance is running (auto-assigned address is released on stop) |
| EBS root volume (gp3) | ≈ $0.08 per GB-month | Billed even while the instance is stopped |
| CloudTrail trail | $0 | The first copy of management events delivered to S3 is free |
| S3 storage | ≈ $0.023 per GB-month | Log files are a few KB each |
| SNS email | $0 at this volume | Well under the free tier |
| EventBridge (AWS service events) | $0 | Events from AWS services on the default bus are free |

**While the instance runs:** ≈ $0.0154/hour ≈ **$0.37/day**.
**While the instance is stopped:** the 15 GiB root volume still costs ≈ $1.20/month ≈ **$0.04/day**, plus ≈ $0.10/month for the CloudWatch alarm. The credit figure keeps rising slowly between sessions for that reason.

## Session journal

| Date | Resources running | Hours | Estimated cost | Credit shown in Learner Lab | Shutdown done? |
|---|---|---|---|---|---|
| 2026-10-02 | `cis260-target` (from ~12:10 PM CDT), trail, bucket, topic | Session 10:28 AM – ~2:28 PM CDT (4-hour timer) | ≈ $0.04 for the instance + IPv4 address | **Used $1.4 of $50** (read 3:40 PM CDT; includes all earlier usage) | Lab session expired on its own, which stops running instances. Confirmed at the next session (2026-10-22): the instance was stopped, because Start Lab had to start it (`StartInstances` by `sys4246727`, 23:43:48 UTC) |
| 2026-10-22 | `cis260-target` 23:43–00:26 UTC (~42 min); `cis260-test-client` 23:53–00:06 UTC (~13 min); Lambda 9 runs; CloudShell; S3/SNS at a few KB | ~1 h of lab time | ≈ $0.02 (2 × t3.micro + public IPv4; Lambda, CloudShell, SNS, EventBridge ≈ $0) | **Used $2.4 of $50** (read 11:30 PM CDT after the lab ended; the display can lag several hours) | Yes: client terminated, client group deleted, target stopped 00:25:57 UTC |
| 2026-12-04 | `cis260-target` (started by Start Lab at about 12:22 PM CST), demo recording session; CloudShell not used | ~1 h | ≈ $0.02 (t3.micro + public IPv4; Lambda, SNS, EventBridge ≈ $0) | **Used $4.6 of $50** (read about 12:30 PM CST; includes the disk cost of the stopped server since October 22) | Test rule removed on camera (0 inbound rules); the lab timer stops the instance when the session ends |
