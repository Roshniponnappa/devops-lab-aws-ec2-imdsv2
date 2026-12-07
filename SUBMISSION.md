# Submission

https://github.com/Roshniponnappa/devops-lab-aws-ec2-imdsv2

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the command and the (redacted) output that fetched the role credentials from `169.254.169.254` with IMDSv1. Which three values did you get and what could you do with them from your laptop?

**Your answer:**

<!-- replace this line with your answer -->

### Q2. Paste the `aws ec2 modify-instance-metadata-options` you used and the failed request afterwards. What is different about an IMDSv2 request, and why does a simple SSRF bug usually fail against it?

**Your answer:**

<!-- replace this line with your answer -->

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

<!-- replace this line with yoshni@DESKTOP-LE5R97E:~/devops-lab-aws-ec2-imdsv2$ ./verify.sh
Your handle (from your IAM user name): roshni
== The server ==
PASS  one running server tagged lab=aws-ec2-imdsv2 and student=roshni
PASS  IMDSv2 is REQUIRED (HttpTokens = required)
PASS  the hop limit is 1 (a container or a proxy one hop away cannot reach the metadata service)
PASS  the metadata service is still enabled (the role must keep working)
PASS  a role is attached through an instance profile
PASS  the role has no AWS managed policy (the broad AmazonS3ReadOnlyAccess is gone)
PASS  any permission it still has is narrow: no '*' in actions or resources (an empty policy is fine)
PASS  SSH (22) is allowed from one /32 address only
PASS  only ports 22 and 80 are open
== The attack, from inside the server ==
PASS  IMDSv1 (a plain GET, the way an SSRF bug makes it) is refused with 401
PASS  IMDSv2 (PUT for a token, then GET with the token) still works: 200
PASS  Clippy still answers on port 80

ALL CHECKS PASSED (12/12)our answer -->

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

<!-- replace this line with your answer -->
