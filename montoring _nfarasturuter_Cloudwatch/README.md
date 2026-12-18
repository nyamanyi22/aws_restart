# AWS CloudWatch Monitoring and Infrastructure Lab

![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)
![Service](https://img.shields.io/badge/Service-CloudWatch-purple)
![Management](https://img.shields.io/badge/Service-Systems%20Manager-blue)
![Project](https://img.shields.io/badge/Project-Hands--On%20Lab-success)

## 1. Project Overview

This project documents a hands-on AWS monitoring lab using Amazon CloudWatch, the CloudWatch Agent, AWS Systems Manager, Amazon SNS, Amazon EventBridge, and AWS Config.

The lab focused on extending the default EC2 monitoring data with operating-system metrics and Apache HTTP Server logs. It also demonstrated how to create log-based metrics and alarms, send notifications, detect EC2 state changes, and evaluate resource compliance.

## 2. Objectives

- Install and configure the CloudWatch Agent on an EC2 instance.
- Collect Apache access and error logs.
- Collect CPU, disk, memory, swap, and disk I/O metrics.
- Create a CloudWatch Logs metric filter for HTTP 404 responses.
- Create an alarm and SNS email notification.
- Review EC2 host-level metrics in the CloudWatch console.
- Send a notification when an EC2 instance stops or terminates.
- Evaluate AWS resources with AWS Config managed rules.

## 3. AWS Services and Tools

| Service or Tool | Purpose |
|---|---|
| Amazon EC2 | Application server and monitoring target |
| Amazon CloudWatch | Metrics, alarms, and log collection |
| CloudWatch Agent | Collects host metrics and application logs |
| AWS Systems Manager | Installs and manages the CloudWatch Agent |
| Systems Manager Parameter Store | Stores the CloudWatch Agent configuration |
| Amazon CloudWatch Logs | Stores Apache access and error logs |
| Amazon SNS | Delivers alarm and event notifications |
| Amazon EventBridge | Detects EC2 instance state-change events |
| AWS Config | Evaluates resource configuration against rules |
| Apache HTTP Server | Generates website access and error logs |

## 4. Monitoring Architecture

```text
                         Internet
                            |
                            v
                    Apache HTTP Server
                    EC2 Web Server
                            |
              +-------------+-------------+
              |                           |
              v                           v
      Apache access/error logs      Host metrics
      /var/log/httpd/access_log     CPU, disk,
      /var/log/httpd/error_log       memory, swap
              |                           |
              v                           v
       CloudWatch Agent -----------------+
              |
              v
       Systems Manager
       Run Command and
       Parameter Store
              |
              +-------------------------+
              v                         v
     CloudWatch Logs             CloudWatch Metrics
              |                         |
              v                         v
     Metric filter: 404        CWAgent metrics
              |
              v
     CloudWatch Alarm
              |
              v
        SNS email topic

EventBridge detects EC2 stopped or terminated events
                        |
                        v
                    SNS topic

AWS Config evaluates tagging and EBS attachment rules
```

## 5. CloudWatch Agent Configuration

The CloudWatch Agent configuration is stored in the project:

- [cloudwatch-agent-config.json](configs/cloudwatch-agent-config.json)

The configuration collects Apache logs from:

- `/var/log/httpd/access_log`
- `/var/log/httpd/error_log`

It creates logs in:

- `HttpAccessLog`
- `HttpErrorLog`

Both log streams use the EC2 instance ID as the stream name.

The configuration also collects:

| Metric group | Measurements | Interval |
|---|---|---:|
| CPU | Idle, I/O wait, user, and system usage | 10 seconds |
| Disk | Used percent and free inodes | 10 seconds |
| Disk I/O | I/O time | 10 seconds |
| Memory | Used memory percentage | 10 seconds |
| Swap | Used swap percentage | 10 seconds |

![CloudWatch Agent configuration](screenshort/cloudwatch-managemenAgent.png)

![CloudWatch Agent success](screenshort/cloudwatchagent-succefull.png)

## 6. Lab Procedure

### Step 1: Install the CloudWatch Agent

I used AWS Systems Manager Run Command to install `AmazonCloudWatchAgent` on the EC2 web-server instance.

1. Open **Systems Manager**.
2. Open **Run Command**.
3. Select `AWS-ConfigureAWSPackage`.
4. Set the action to **Install**.
5. Enter `AmazonCloudWatchAgent` as the package name.
6. Select the EC2 web-server instance.
7. Run the command and wait for a successful result.

![CloudWatch Run Command](screenshort/run-command.png)

![Successful package installation](screenshort/succesful-run%20command.png)

### Step 2: Store the Agent Configuration

I stored the agent JSON configuration in Systems Manager Parameter Store.

1. Open **Systems Manager → Parameter Store**.
2. Choose **Create parameter**.
3. Name the parameter `Monitor-Web-Server`.
4. Use the `String` parameter type.
5. Paste the contents of [cloudwatch-agent-config.json](configs/cloudwatch-agent-config.json).
6. Create the parameter.

![Create Parameter Store configuration](screenshort/create-parameter-store.png)

![Parameter created](screenshort/parameter-created.png)

### Step 3: Start the CloudWatch Agent

I used the `AmazonCloudWatch-ManageAgent` document to configure the agent.

The configuration used:

- Action: `configure`
- Mode: `ec2`
- Configuration source: `ssm`
- Parameter name: `Monitor-Web-Server`
- Restart: `yes`

After the command completed successfully, the agent began sending Apache logs and host metrics to CloudWatch.

![Starting the CloudWatch Agent](screenshort/cloudwatch-managemenAgent.png)

![Agent Run Command success](screenshort/output-step2-success.png)

## 7. Apache Log Collection

### Step 1: Generate Access Logs

I opened the EC2 public URL to confirm that the Apache test page was accessible.

I then requested an invalid URL to generate an HTTP 404 response.

The access log contains the HTTP status code, while Apache's error log records additional server-side error details.

![Web server page](screenshort/accesing-page.png)

![Invalid page request](screenshort/accsing%20-invalid-page.png)

### Step 2: Review CloudWatch Log Groups

I opened **CloudWatch → Logs → Log groups** and reviewed:

- `HttpAccessLog`
- `HttpErrorLog`

I selected the EC2 instance stream and verified that Apache requests appeared as CloudWatch log events.

![CloudWatch log groups](screenshort/log-groups.png)

![Web server log stream](screenshort/log-streams-of-websever.png)

## 8. HTTP 404 Metric Filter and Alarm

### Step 1: Create the Metric Filter

In the `HttpAccessLog` log group, I created a metric filter that detects HTTP 404 responses.

| Setting | Value |
|---|---|
| Filter pattern | `[ip, id, user, timestamp, request, status_code=404, size]` |
| Filter name | `404Errors` |
| Metric namespace | `LogMetrics` |
| Metric name | `404Errors` |
| Metric value | `1` |

I tested the pattern against the instance log stream before creating the filter.

![Creating the 404 metric filter](screenshort/create-metric-filter.png)

![Successful metric filter](screenshort/metric-created-succesful.png)

### Step 2: Create the Alarm

I created a CloudWatch alarm from the metric filter.

| Setting | Value |
|---|---|
| Metric | `LogMetrics/404Errors` |
| Period | 1 minute |
| Threshold | Greater than or equal to 5 |
| Evaluation | Lab procedure |
| Notification | SNS email topic |

I subscribed an email address to the SNS topic and confirmed the subscription before testing the alarm. An unconfirmed SNS subscription cannot receive notifications.

![Creating the alarm](screenshort/creating-alarms.png)

![Alarm created](screenshort/alarm-created-successful.png)

### Step 3: Test the Alarm

I generated several fake page requests, such as `/a`, `/b`, `/c`, `/d`, `/e`, and `/f`, within a short period.

After the required alarm period, the alarm evaluated the number of 404 log events and changed to the alarm state when at least five occurrences were detected.

CloudWatch alarm behavior depends on the alarm's evaluation settings and the evaluation periods configured during creation.

## 9. Reviewing Host Metrics

The EC2 **Monitoring** tab provides default EC2 and hypervisor metrics. It does not provide every operating-system metric by itself.

To review metrics collected by the CloudWatch Agent:

1. Open **CloudWatch**.
2. Open **Metrics → All metrics**.
3. Select the `CWAgent` namespace.
4. Review CPU, disk, memory, and swap metrics.

Example metric dimensions include:

- `host`
- `device`
- `fstype`
- `path`

The CloudWatch Agent metrics confirm that collection is occurring inside the EC2 operating system rather than only from the EC2 hypervisor.

## 10. EC2 State-Change Notifications

I used Amazon EventBridge to detect EC2 instance lifecycle state changes.

### Procedure

1. Open **Amazon EventBridge**.
2. Create a rule named `Instance_Stopped_Terminated`.
3. Select AWS service events as the source.
4. Select **EC2** as the service.
5. Select **EC2 Instance State-change Notification**.
6. Match the `stopped` and `terminated` states.
7. Use an SNS topic as the target.
8. Create the rule.

An SNS email subscription for the selected topic must be confirmed before notifications can be received.

Stopping or terminating the instance sends an event to the target after the state change is observed.

## 11. AWS Config Compliance Checks

AWS Config was configured to evaluate the account using managed rules.

### Required Tags Rule

The `required-tags` managed rule was configured with:

| Parameter | Value |
|---|---|
| Tag key | `project` |

Resources with a `project` tag may be marked compliant. Resources missing the tag may be marked non-compliant.

### EC2 Volume In-Use Check

The `ec2-volume-inuse-check` managed rule evaluates whether EBS volumes are attached to EC2 instances.

- Attached volumes may be compliant.
- Unattached volumes may be non-compliant.

AWS Config evaluation can take several minutes after a rule is added or after a resource changes. Refreshing or selecting the rule can reveal compliance and non-compliance results.

## 12. Cleanup

After completing the lab:

1. Stop or terminate the EC2 web-server instance.
2. Remove the CloudWatch Agent parameter if it is no longer needed.
3. Delete test log groups and log streams where appropriate.
4. Delete the 404 alarm and metric filter if they are no longer required.
5. Delete temporary EventBridge rules.
6. Review AWS Config recorder and managed-rule settings.
7. Delete unused SNS topics and subscriptions.
8. Review attached and unattached EBS volumes.
9. Confirm whether the EC2 instance and associated resources are still generating charges.

Do not delete AWS resources that are required by another lab or project.

## 13. Troubleshooting Summary

| Issue | Investigation | Resolution or lesson |
|---|---|---|
| Default EC2 metrics lack memory and disk usage | Reviewed the EC2 Monitoring tab | Install the CloudWatch Agent for operating-system metrics |
| Agent configuration did not apply | Checked Run Command status | Confirm the Parameter Store location and agent document settings |
| No Apache 404 logs appeared | Generated invalid page requests and refreshed the log stream | Confirm Apache logging paths and agent collection settings |
| Alarm did not produce an email | Reviewed SNS subscription and alarm state | Confirm the SNS subscription and evaluate alarm thresholds |
| Event notification was missing | Checked EventBridge rule and SNS topic | Confirm the rule matches the EC2 state and the subscription is active |
| AWS Config result was delayed | Waited for resource evaluation | Managed-rule evaluations are not always immediate |

## 14. Key Learnings

- Default EC2 metrics do not include every operating-system metric.
- The CloudWatch Agent extends visibility into CPU, disk, memory, swap, and logs.
- Systems Manager can install and configure monitoring software without interactive SSH access.
- Parameter Store can centrally hold agent configuration.
- CloudWatch Logs metric filters convert log patterns into numerical metrics.
- SNS requires an active subscription to deliver email notifications.
- EventBridge can notify administrators of EC2 lifecycle changes.
- AWS Config evaluates infrastructure against managed compliance rules.

## 15. Project Structure

```text
montoring _nfarasturuter_Cloudwatch/
├── README.md
├── configs/
│   └── cloudwatch-agent-config.json
└── screenshort/
    ├── accesing-page.png
    ├── accsing -invalid-page.png
    ├── alarm-created-successful.png
    ├── cloudwatchagent-succefull.png
    ├── cloudwatch-managemenAgent.png
    ├── create-metric-filter.png
    ├── create-parameter-store.png
    ├── creating-alarms.png
    ├── log-groups.png
    ├── log-streams-of-websever.png
    ├── metric-created-succesful.png
    ├── output-step1-unsatisfied.png
    ├── output-step2-success.png
    ├── parameter-created.png
    ├── run-command.png
    └── succesful-run command.png
```

## Security Notice

This repository is for educational and portfolio purposes.

Do not commit AWS credentials, access keys, session tokens, private certificates, or sensitive log data. Review screenshots for account IDs, instance IDs, IP addresses, email addresses, bucket names, and resource names before publishing.
