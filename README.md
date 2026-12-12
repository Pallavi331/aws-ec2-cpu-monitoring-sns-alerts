# 🚀 AWS EC2 CPU Monitoring & SNS Email Alerting

## STEP-1: PROJECT CONFIGURATION

| Configuration | Requirement |
|---|---|
| Project Name | AWS EC2 CPU Monitoring & SNS Email Alerting |
| Cloud Platform | Amazon Web Services (AWS) |
| Compute Service | Amazon EC2 |
| Monitoring Service | Amazon CloudWatch |
| Alerting Service | CloudWatch Alarms |
| Notification Service | Amazon SNS |
| Notification Method | Email |
| Monitoring Metric | CPU Utilization |
| Project Objective | Monitor EC2 CPU usage and send an email alert when the configured threshold is reached. |

---

## STEP-2: REAL-WORLD SCENARIO

In a real-world environment, administrators need to monitor cloud server performance to ensure that applications run smoothly. High CPU utilization may affect application performance and can indicate that a server is under heavy load.

In this project, an Amazon EC2 instance is monitored using Amazon CloudWatch. A CloudWatch alarm checks the CPU utilization metric against a configured threshold. When CPU utilization reaches the threshold, the alarm sends a notification to an Amazon SNS topic. SNS then delivers an email notification to the subscribed email address.

### Project Objectives

- Launch an EC2 instance.
- Monitor CPU utilization using CloudWatch.
- Create a CloudWatch alarm based on a CPU threshold.
- Configure an SNS topic for notifications.
- Subscribe and confirm an email address.
- Generate CPU load on the EC2 instance for testing.
- Verify that the alarm is triggered and the email notification is received.

---

## STEP-3: ARCHITECTURE

### Architecture Workflow

```text
       +----------------------+
       |     Amazon EC2       |
       |      Instance        |
       +----------+-----------+
                  |
                  | CPU Utilization
                  v
       +----------------------+
       |   Amazon CloudWatch  |
       |       Metrics        |
       +----------+-----------+
                  |
                  | Threshold Evaluation
                  v
       +----------------------+
       |   CloudWatch Alarm   |
       +----------+-----------+
                  |
                  | Alarm Notification
                  v
       +----------------------+
       |    Amazon SNS        |
       |       Topic          |
       +----------+-----------+
                  |
                  | Email Alert
                  v
       +----------------------+
       |     Email Inbox      |
       +----------------------+
```

### Application Workflow

1. An EC2 instance is launched in AWS.
2. Amazon CloudWatch collects the EC2 CPU utilization metric.
3. A CloudWatch alarm evaluates CPU utilization against the configured threshold.
4. CPU stress is generated on the EC2 instance for testing.
5. When the metric reaches the configured threshold, the alarm changes state.
6. The CloudWatch alarm sends a notification to the configured SNS topic.
7. Amazon SNS delivers an email to the confirmed subscriber.

---

## STEP-4: IDENTIFY THE REQUIRED AWS SERVICES

| No. | AWS Service | Purpose |
|---|---|---|
| 1 | Amazon EC2 | Provides the virtual server to be monitored. |
| 2 | Amazon CloudWatch | Collects and displays CPU utilization metrics. |
| 3 | CloudWatch Alarm | Checks CPU utilization against the configured threshold. |
| 4 | Amazon SNS | Sends notifications when the alarm is triggered. |
| 5 | Email Subscription | Receives the SNS notification in an email inbox. |

---

## STEP-5: CREATE THE EC2 INSTANCE

1. Open the AWS Management Console.
2. Navigate to the Amazon EC2 service.
3. Launch an EC2 instance.
4. Select the required Amazon Machine Image (AMI) and instance type.
5. Configure the required instance settings and security group.
6. Launch the instance and wait until it is running.
7. Confirm that the instance is available on the EC2 Instances page.

---

## STEP-6: CONFIGURE CLOUDWATCH CPU MONITORING

1. Open the Amazon CloudWatch service.
2. Navigate to **Metrics**.
3. Select the EC2 metrics.
4. Locate the CPU utilization metric for the required EC2 instance.
5. Open the metric graph and observe the CPU utilization.
6. Use this metric to configure the CloudWatch alarm.

CloudWatch provides CPU utilization information that helps administrators understand the processor usage of an EC2 instance.

---

## STEP-7: CREATE THE CLOUDWATCH ALARM

1. Open CloudWatch in the AWS Management Console.
2. Navigate to **Alarms** and choose **Create alarm**.
3. Select the EC2 CPU utilization metric for the instance.
4. Configure the statistic, evaluation period and threshold.
5. Set the alarm condition according to the required CPU utilization level.
6. Select the SNS topic as the alarm notification action.
7. Review the configuration and create the alarm.

**Note:** The threshold and evaluation settings should match the values configured in the AWS environment.

---

## STEP-8: CREATE THE AMAZON SNS TOPIC

1. Open the Amazon Simple Notification Service (SNS).
2. Navigate to **Topics**.
3. Choose **Create topic**.
4. Select the **Standard** topic type.
5. Enter a suitable topic name.
6. Create the topic.
7. Copy or note the topic ARN for use in the CloudWatch alarm configuration.

---

## STEP-9: CONFIGURE THE EMAIL SUBSCRIPTION

1. Open the SNS topic created for this project.
2. Choose **Create subscription**.
3. Select **Email** as the protocol.
4. Enter the email address that should receive the alerts.
5. Create the subscription.
6. Open the inbox of the subscribed email address.
7. Open the AWS confirmation email and confirm the subscription.
8. Verify that the subscription status is **Confirmed**.

---

## STEP-10: GENERATE CPU STRESS ON THE EC2 INSTANCE

1. Connect to the running EC2 instance using the configured access method.
2. Run a CPU stress test using an appropriate stress-testing utility.
3. Allow the test to generate CPU load.
4. Monitor the CPU utilization metric in CloudWatch.
5. Observe the CPU utilization increase during the test.

**Safety Note:** Only run a stress test on an instance that you are authorized to use. Stop the test after completing the verification.

---

## STEP-11: VERIFY CPU UTILIZATION AND ALARM STATE

1. Return to the CloudWatch CPU utilization metric.
2. Observe the CPU utilization graph while the stress test is running.
3. Verify that CPU utilization increases.
4. In this project test, CPU utilization reached **100%**.
5. Open the CloudWatch alarm and check its state.
6. Verify that the alarm is triggered when the configured condition is met.

---

## STEP-12: VERIFY THE SNS EMAIL NOTIFICATION

1. Open the email inbox used for the SNS subscription.
2. Check for the notification sent by Amazon SNS.
3. Open the email and verify the alarm notification details.
4. Confirm that the email was received after the CloudWatch alarm was triggered.

---

## STEP-13: 📸 PROJECT SCREENSHOTS

### 1. Lambda

![Lambda](https://raw.githubusercontent.com/Pallavi331/aws-ec2-cpu-monitoring-sns-alerts/main/Lambda.png)

### 2. Mail Notification

![Mail](https://raw.githubusercontent.com/Pallavi331/aws-ec2-cpu-monitoring-sns-alerts/main/mail.png)

### 3. S3

![S3](https://raw.githubusercontent.com/Pallavi331/aws-ec2-cpu-monitoring-sns-alerts/main/S3.png)

### 4. SNS

![SNS](https://raw.githubusercontent.com/Pallavi331/aws-ec2-cpu-monitoring-sns-alerts/main/sns.png)

### 5. CloudFormation Drift

![CloudFormation Drift](https://raw.githubusercontent.com/Pallavi331/aws-ec2-cpu-monitoring-sns-alerts/main/CloudFormation-Drifts.png)

### 6. CloudFormation Stack

![CloudFormation Stack](https://raw.githubusercontent.com/Pallavi331/aws-ec2-cpu-monitoring-sns-alerts/main/CloudFormation-stack.png)

---

## STEP-14: LEARNING OUTCOMES

- Understanding Amazon EC2 instance management.
- Monitoring CPU utilization using Amazon CloudWatch.
- Creating and configuring CloudWatch alarms.
- Creating an Amazon SNS topic.
- Configuring and confirming an email subscription.
- Generating CPU stress for monitoring tests.
- Understanding how automated alerts help administrators monitor cloud resources.

---

## STEP-15: KEY TAKEAWAY

This project demonstrates how Amazon EC2, Amazon CloudWatch and Amazon SNS can be integrated to monitor CPU utilization and send automated email notifications.

CloudWatch helps identify high CPU usage, while SNS delivers alerts to the subscribed email address. This monitoring and alerting workflow helps administrators identify potential performance issues and take action.

---

## 👩‍💻 AUTHOR

**Pallavi**
