# Lesson 1: First Steps Into AWS

**Room:** TryHackMe — First Steps Into AWS

**Level / duration:** Easy · approximately 30 minutes
**Purpose:** Learn how the TryHackMe AWS sandbox, AWS Console, CloudShell, and AWS CLI fit together.

## Contents

- [Learning objectives and prerequisites](#1-learning-objectives-and-prerequisites)
- [Core concepts](#2-core-concepts)
- [Practical walkthrough](#3-practical-walkthrough)
- [AWS CLI profiles and environment variables](#4-aws-cli-profiles-and-environment-variables)
- [Troubleshooting and common mistakes](#5-troubleshooting-and-common-mistakes)
- [Exercises](#6-exercises)
- [Knowledge check](#7-knowledge-check)
- [Quick reference](#8-quick-reference)
- [References](#9-references)
- [Summary](#summary)

## 1. Learning objectives and prerequisites

After completing this lesson, you should be able to:

- Generate and manage a temporary TryHackMe AWS environment.
- Sign in to its AWS Console and identify the account and active region.
- Use CloudShell to check the current AWS identity and configuration.
- Configure the AWS CLI in the AttackBox or a local terminal.
- Read AWS CLI help and run simple read-only commands.
- Choose between named profiles and environment variables without exposing credentials.

**Prerequisite:** Basic Linux command-line knowledge. No AWS background is required.

## 2. Core concepts

### TryHackMe AWS environment

The room provides a sandbox AWS account for practice. The room's **Cloud Details** panel manages that environment and supplies the Console link and temporary credentials. A lab is created for a room, not as a permanent personal AWS account.

| Environment state | Meaning |
|---|---|
| **No allocation** | No AWS lab is currently provisioned for this room. |
| **Provisioning** | TryHackMe is creating or resetting the lab. |
| **Ready** | The lab is available; connection details are in **Credentials**. |
| **Terminating** | The lab is being deallocated and cleaned up. |

Use the buttons deliberately:

- **Generate Environment** allocates the room's lab.
- **Reset Environment** replaces the current allocation; lab progress is lost.
- **Terminate Environment** deallocates and cleans up the lab; progress is lost.
- **Extend** adds one hour to the default approximately two-hour allocation, once.

Provisioning may take longer during busy periods—up to about ten minutes if it does not start within the first minute. The lab flow is:

```mermaid
stateDiagram-v2
    [*] --> NoAllocation
    NoAllocation --> Provisioning: Generate Environment
    Provisioning --> Ready: Lab allocated
    Ready --> Provisioning: Reset Environment
    Ready --> Terminating: Terminate or expire
    Terminating --> NoAllocation: Cleanup complete
```

The diagram shows that resetting is not a harmless refresh: it replaces the active allocation. Termination or expiry also removes the current lab state.

### AWS Console, CloudShell, and AWS CLI

- **AWS Console:** The web interface for finding services and managing AWS resources.
- **CloudShell:** A browser-based terminal opened from the Console. It has the AWS CLI installed and is already authenticated to the Console session.
- **AWS CLI:** A command-line tool that sends requests to AWS services. It can run in CloudShell, the TryHackMe AttackBox, or a supported local machine.

```mermaid
flowchart LR
    Room[TryHackMe room] -->|Cloud Details| Lab[Temporary AWS lab]
    Lab -->|Console link and credentials| Console[AWS Console]
    Console -->|Integrated session| Shell[CloudShell]
    Credentials[Lab CLI credentials] -->|Configure profile or environment| CLI[AttackBox or local AWS CLI]
    Shell --> Services[AWS services]
    CLI --> Services
```

CloudShell uses the Console's active session. A separate CLI in the AttackBox or on a workstation needs its own configuration with the room's credentials.

### Account and region

An AWS account is the security and resource boundary for the lab. A **region** is a geographic AWS location; many resources are region-specific. TryHackMe usually deploys this lab in **`us-east-1`** (US East, N. Virginia), unless a room says otherwise.

When a resource appears to be missing, check both the active account and region before assuming it does not exist. Resource IDs and outputs can differ between deployments; compare the relevant type of value rather than expecting another user's IDs to match.

## 3. Practical walkthrough

### A. Provision the lab and sign in

1. Open the TryHackMe room and select **Cloud Details**.
2. In the **Environment** tab, select **Generate Environment**.
3. Wait until the status is **Ready**. If it is still provisioning, wait rather than repeatedly resetting it.
4. Open **Credentials**. It contains the AWS Console link, username, Console password, and CLI access key details.
5. Open the Console link and sign in with the supplied username and password.
6. Confirm the account name from the Console account menu. The room's account name is **`LabRoom`**.
7. Confirm the region selector in the upper-right. The expected default is **`us-east-1`**.

The Credentials tab holds secrets. Do not copy real values into these notes, screenshots, scripts, or source control. Use them only in the authorized lab.

### B. Find services in the AWS Console

The main Console areas used in this room are:

| Console area | What it is for |
|---|---|
| Top navigation | Global search, CloudShell, region selector, and account menu |
| Services menu | Browse service categories or open a service directly |
| Console Home | Recently visited services, shortcuts, and widgets |

To open a service, type its name in the Console search area or select it from **Services**. Check the region selector before looking for a regional resource. The room's default-region answer is **`us-east-1`**.

### C. Check identity and region in CloudShell

1. Select the CloudShell terminal icon in the Console. The shell opens in a drawer; startup may take around 30–60 seconds.
2. Check which identity AWS recognizes:

   ```bash
   aws sts get-caller-identity
   ```

   The JSON response has the keys `Account`, `Arn`, and `UserId`. These identify the account and caller; do not share the returned identifiers unnecessarily. The room asks for the key names in alphabetical order: **`Account,Arn,UserId`**.

3. Inspect which configuration sources are active:

   ```bash
   aws configure list
   ```

   This shows the active profile, credential source, and region source. CloudShell credentials are supplied by its session; they do not have to appear as a locally configured profile.

4. Check CloudShell's region using either command:

   ```bash
   echo $AWS_DEFAULT_REGION
   ```

   ```bash
   aws ec2 describe-availability-zones \
     --output text \
     --query 'AvailabilityZones[0].[RegionName]'
   ```

   In this room, the expected region is `us-east-1`. CloudShell commands run in its current region.

### D. Configure the AWS CLI in the AttackBox

Use CloudShell if you only need a quick command. Use this setup when practicing from the AttackBox or a local terminal.

1. If needed, install the AWS CLI by following the [official AWS CLI installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
2. Confirm it is installed:

   ```bash
   aws --version
   ```

3. Start the interactive default-profile setup:

   ```bash
   aws configure
   ```

   Enter the Access Key ID and Secret Access Key from the room's Credentials tab. For this lab, enter `us-east-1` for the default region and `json` for the default output format. Never put actual secret values in this document.

4. Verify the selected configuration and identity:

   ```bash
   aws configure list
   aws sts get-caller-identity
   ```

The room's identity output should refer to the lab account. Do not compare the literal account or user IDs with examples from other runs; those identifiers are environment-specific.

> **Session-token note:** `aws configure` prompts for an access key and secret key, but not a session token. If the lab explicitly supplies a session token, configure it for the same profile or export it in the same shell as the other credentials. Never omit a required token or substitute credentials from another account.

Some rooms or commands may require an additional plugin, such as the AWS Systems Manager Session Manager plugin. Install one only when the room or command requires it.

### E. Explore AWS CLI command structure

The general structure is:

```text
aws <service> <operation> [parameters] [--region <region>] [--output <format>]
```

| Part | Purpose |
|---|---|
| `aws` | Invokes the AWS CLI. |
| `<service>` | Selects a service, such as `ec2`, `s3`, or `sts`. |
| `<operation>` | Selects an action, such as `describe-regions` or `list-groups`. |
| `[parameters]` | Supplies operation-specific filters or values. |
| `--region` | Overrides the configured region for this command. |
| `--output` | Selects the output format: `json`, `text`, or `table`. |

Use help at progressively narrower levels:

```bash
aws help
aws ec2 help
aws ec2 describe-regions help
```

Try the room's examples:

```bash
aws ec2 describe-regions \
  --query "Regions[].RegionName" \
  --output text
```

`--query` filters the response using a JMESPath expression; here it selects region names. The order and available regions in the result can vary.

```bash
aws iam list-groups
```

This requests the IAM groups visible to the caller. Results depend on the lab's current resources and the caller's permissions.

```bash
aws s3 ls
```

This lists S3 buckets visible to the configured identity. In the room's exercise, identify the bucket whose name contains the account-ID portion; its prefix is **`firststeps`**.

For the room's EC2 help question, the first listed command in its CLI is **`accept-address-transfer`**. Help output can vary with AWS CLI version, so use the command list in the provided AttackBox or the room's expected environment.

Read-only commands are useful for exploration, but still return only what the current identity is permitted to see. Understand a command before running it; commands that create, change, or delete resources can affect the lab.

## 4. AWS CLI profiles and environment variables

The CLI can read credentials and settings from profile files or environment variables. A profile is a named set of AWS settings. Profiles are useful when switching accounts; environment variables are convenient for a short shell session.

| Detail | Local profile files | Environment variables |
|---|---|---|
| Linux/macOS location | `~/.aws/credentials` stores keys and session tokens; `~/.aws/config` stores region and output settings. | Current shell; `~/.bashrc` can set values for interactive Bash shells. |
| Windows location | `%USERPROFILE%\.aws\credentials` and `%USERPROFILE%\.aws\config` | Current terminal/session |
| Profile layout | Credentials file: `[default]` or `[thm]`. Config file: `[default]` or `[profile thm]`. | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, optional `AWS_SESSION_TOKEN`, and `AWS_DEFAULT_REGION` |
| Advantages | Keeps settings organized and makes switching straightforward with `--profile`. | Fast to set for a single shell session. |
| Caution | Credential files contain secrets and must be protected. | Values can override profile credentials and can be forgotten in the environment. |

Example profile files (placeholders only):

```ini
# ~/.aws/credentials
[thm]
aws_access_key_id = <ACCESS_KEY>
aws_secret_access_key = <SECRET_KEY>
aws_session_token = <SESSION_TOKEN>
```

```ini
# ~/.aws/config
[profile thm]
region = us-east-1
output = json
```

Create/update a profile using the CLI:

```bash
aws configure set aws_access_key_id "<ACCESS_KEY>" --profile thm
aws configure set aws_secret_access_key "<SECRET_KEY>" --profile thm
aws configure set aws_session_token "<SESSION_TOKEN>" --profile thm
aws configure set region "us-east-1" --profile thm
```

Use it for one command:

```bash
aws sts get-caller-identity --profile thm
```

### Environment variables in the current shell

Exports apply to the current shell and the processes it starts:

```bash
export AWS_ACCESS_KEY_ID="<ACCESS_KEY>"
export AWS_SECRET_ACCESS_KEY="<SECRET_KEY>"
export AWS_SESSION_TOKEN="<SESSION_TOKEN>"
export AWS_DEFAULT_REGION="us-east-1"
aws sts get-caller-identity
```

Use the session-token export only when the lab provides one. These values may be visible to child processes, so keep them within the lab session and clear them when finished:

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_DEFAULT_REGION
```

### Persisting environment variables with `~/.bashrc`

`~/.bashrc` is a Bash startup file read by interactive, non-login Bash shells. Adding exports there makes them available in future interactive Bash terminals. For example:

```bash
# ~/.bashrc
export AWS_DEFAULT_REGION="us-east-1"
```

To apply edits to the current shell without opening another terminal:

```bash
source ~/.bashrc
```

Avoid saving access keys or temporary lab session tokens in `.bashrc`: they persist on disk and are loaded into later terminals. For lab credentials, prefer a dedicated named profile or exports in a temporary shell. Remove any lab-specific lines from `.bashrc` after use.

### Which settings are active?

Credential environment variables can take precedence over credentials in profile files. Use `--profile <name>` to explicitly select a profile for a command; otherwise `AWS_PROFILE` can select a profile, and the default profile is used when neither is set. Command-specific options such as `--region` override the corresponding default for that command.

Check the source of the active values instead of guessing:

```bash
aws configure list
```

## 5. Troubleshooting and common mistakes

| Symptom | Likely cause | What to check |
|---|---|---|
| CloudShell is not ready yet | The shell is still starting. | Wait for the startup indicator to finish; initial startup can take around 30–60 seconds. |
| AWS resource is missing | Wrong region/account, or insufficient permissions. | Check the Console region and account menu; run `aws sts get-caller-identity` and `aws configure list`. |
| Console sign-in fails | Wrong lab URL or credentials, or the environment is not ready. | Confirm **Ready** in Cloud Details, then use the Console link and matching Credentials tab. |
| CLI reports missing/invalid credentials | CLI is not configured, wrong profile is selected, or a session token is missing/expired. | Check `aws configure list`; verify the lab credentials and token, if provided. Do not paste credentials into chat or logs. |
| Console and CLI show different resources | The identity, region, permissions, or lab allocation differs. | Compare active account, region, and profile; remember resource IDs differ between deployments. |
| CLI says `AccessDenied` | The lab identity lacks permission for that operation. | Check the command and service help; do not try to bypass the lab's permissions. |
| Environment is taking a long time to start | High demand or a provisioning delay. | Wait; allocation can take up to about ten minutes during busy periods. Reset only if the room recommends it. |
| A command's result differs from the room example | CLI version, permissions, region, or resource state differs. | Check the command help, active identity, region, and output format. Treat unique IDs as examples, not constants. |

Common habits:

- Check region and identity before troubleshooting a missing resource.
- Use `help` before trying an unfamiliar operation.
- Prefer read-only inspection until you understand an operation's effects.
- Do not reset or terminate as a first troubleshooting step; both discard lab progress.

## 6. Exercises

### Exercise 1 — Console orientation

1. Generate the room environment and wait for **Ready**.
2. Sign in through the supplied Console link.
3. Find the account name and region.

**Expected result:** Account name `LabRoom`; region `us-east-1`, unless the room specifies otherwise.

### Exercise 2 — Identity and region

1. Open CloudShell.
2. Run `aws sts get-caller-identity`.
3. Run `aws configure list`.
4. Check the region with `echo $AWS_DEFAULT_REGION`.

**Validation:** You can identify the caller and confirm that the active region is the expected lab region, without recording secret values.

### Exercise 3 — CLI discovery

1. Run `aws ec2 help` and find the first command in the room's CLI.
2. Run `aws s3 ls`.
3. Use `aws ec2 describe-regions --query "Regions[].RegionName" --output text`.

**Validation:** Identify `accept-address-transfer` in the room's EC2 help output and the `firststeps` prefix in the relevant S3 bucket name. The region list should contain `us-east-1`.

## 7. Knowledge check

1. Where do you find the Console link and lab credentials?
2. What is the room's default AWS region?
3. Which command shows the AWS identity currently making CLI requests?
4. What are the identity response keys in alphabetical order?
5. What does `--region` change for a command?
6. Why should lab secrets not be saved in `.bashrc`?
7. What is the effect of resetting or terminating the environment?

<details>
<summary>Answers</summary>

1. **Cloud Details → Credentials**, after the environment is **Ready**.
2. `us-east-1`, unless the room specifies otherwise.
3. `aws sts get-caller-identity`
4. `Account,Arn,UserId`
5. It selects the region for that command rather than using the configured default.
6. `.bashrc` persists on disk and loads its values into later interactive Bash shells.
7. The current lab allocation and its progress are lost.

</details>

## 8. Quick reference

| Task | Command |
|---|---|
| Check AWS CLI installation | `aws --version` |
| Configure the default profile | `aws configure` |
| Inspect active configuration sources | `aws configure list` |
| Identify the caller | `aws sts get-caller-identity` |
| Read service help | `aws <service> help` |
| List regions | `aws ec2 describe-regions --query "Regions[].RegionName" --output text` |
| List S3 buckets | `aws s3 ls` |
| Use a named profile | `aws sts get-caller-identity --profile thm` |
| Set a one-command region | Add `--region <region>` |
| Set an output format | Add `--output json`, `--output text`, or `--output table` |

## 9. References

- [TryHackMe — First Steps Into AWS](https://tryhackme.com/room/awsfirststeps)
- [AWS CLI installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [AWS CLI command reference](https://docs.aws.amazon.com/cli/latest/)

## Summary

Generate the TryHackMe sandbox, wait until it is **Ready**, and sign in with the room's credentials. Confirm the account and `us-east-1` region, then use CloudShell or configure the AWS CLI in the AttackBox. Verify the active identity with STS, learn commands through CLI help, and inspect resources with read-only commands. Keep credentials private, check account and region when results differ, and terminate the environment when finished.
