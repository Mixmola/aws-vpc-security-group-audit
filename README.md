# AWS VPC Security Group Audit

I audited security groups the way a junior cloud security analyst would: I created deliberately risky rules in a custom VPC, identified them, rated their severity, fixed them using least privilege, and verified the fixes.

## Environment
- Personal AWS free-tier account (new AWS experience)
- Custom VPC `audit-lab-vpc` (`10.0.0.0/16`), created with "VPC only" to avoid NAT gateway and Elastic IP costs
- No instances were launched, so the groups were not attached to anything

## Findings

| ID | Group | Finding | Risk | Severity |
|----|-------|---------|------|----------|
| F1 | open-ssh | SSH (22) open to `0.0.0.0/0` | Brute-force and unauthorized remote access | High |
| F2 | open-all | All traffic open to `0.0.0.0/0` | Every port reachable from the internet | High |
| F3 | open-db | MySQL (3306) open to `0.0.0.0/0` | Database exposed to attack and data theft | High |
| F4 | unused | Unattached group with no clear owner | Clutter and accidental reuse | Low |

![Before open-ssh](screenshots/01-open-ssh-before.png)

![After open-ssh](screenshots/02-open-ssh-after.png)

![Before open-all](screenshots/03-open-all-before.png)

![After open-all](screenshots/04-open-all-after.png)

![Before open-db](screenshots/05-open-db-before.png)

![After open-db](screenshots/06-open-db-after.png)

![Unused group before deletion](screenshots/07-unused-before.png)

![Unused group after deletion](screenshots/08-unused-after.png)

### Attachment check
Network Interfaces showed no resources using any of the groups, so these are **potential** exposures. If an instance were attached, the same rules would expose it directly.

![No attachments](screenshots/09-no-attached-resources.png)

## Remediation

| ID | Before | After |
|----|--------|-------|
| F1 | SSH from `0.0.0.0/0` | SSH from my IP only (`/32`) |
| F2 | All traffic from `0.0.0.0/0` | Only HTTPS (443) from `10.0.0.0/16` |
| F3 | 3306 from `0.0.0.0/0` | 3306 from `10.0.0.0/16` only |
| F4 | Unattached group | Deleted |

## Verification
No rule contains `0.0.0.0/0` in the remaining groups, and the unused group is gone.

## Limitations
- No instance was launched, so I could not test real connectivity. Findings are based on rule review.
- I left VPC flow logs off to avoid costs.
- The default VPC was left in place.

## What I Learned

This project helped me understand how AWS security groups control traffic entering and leaving cloud resources. I learned how risky inbound rules, especially unrestricted access from `0.0.0.0/0`, can create unnecessary exposure. I also gained practical experience reviewing security group rules, identifying potential risks, applying least-privilege restrictions, and verifying the changes. One important lesson was that a risky rule does not automatically mean a resource is exposed; I had to check whether the security groups were attached to any network interfaces.

## What I'd Improve
- Use AWS Systems Manager Session Manager instead of open SSH.
- Reference security groups as sources instead of IP ranges.
- Enable VPC flow logs and alerts on rule changes.
