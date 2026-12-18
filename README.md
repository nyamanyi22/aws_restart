# AWS Cloud and Machine Learning Portfolio

![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)
![Focus](https://img.shields.io/badge/Focus-Cloud%20%26%20Machine%20Learning-blue)
![Portfolio](https://img.shields.io/badge/Portfolio-Hands--On%20Labs-success)

A collection of hands-on AWS labs documenting cloud infrastructure, monitoring, auditing, and machine-learning workflows. Each project README describes its objectives, implementation steps, tools, and lessons learned, with screenshots and configuration files where available.

## Projects

| Project | Overview | Technologies |
|---|---|---|
| [EC2 Web Server Lab](./ec2-lab/README.md) | Provision and configure an EC2 web server, deploy Apache, test connectivity, review monitoring, and practice instance and EBS management. | Amazon EC2, Amazon Linux, Apache, EBS, security groups |
| [CloudTrail Audit Lab](./cloud-trail-lab/README.md) | Create an audit trail, investigate account activity, analyze events with command-line tools and Athena, and practice incident response. | AWS CloudTrail, Amazon Athena, AWS CLI, Linux |
| [CloudWatch Monitoring Lab](./montoring%20_nfarasturuter_Cloudwatch/README.md) | Collect EC2 host metrics and Apache logs, create a 404 metric filter and alarm, receive state-change notifications, and check resource compliance. | Amazon CloudWatch, Systems Manager, SNS, EventBridge, AWS Config |
| [SageMaker XGBoost Lab](./aws-sagemaker-lab/README.md) | Prepare and split a biomedical dataset, upload CSV data to S3, and train a binary classification model. | Amazon SageMaker, Amazon S3, XGBoost, Python, pandas, scikit-learn |

## Skills Practiced

- Cloud resource provisioning and lifecycle management
- Linux and web-server administration
- AWS networking and security-group configuration
- Monitoring, log collection, metric filters, and alarms
- Audit-event investigation and basic incident response
- Data preparation, stratified splitting, and managed model training
- Cloud resource cleanup and cost awareness

## Repository Structure

```text
aws_restart/
├── README.md
├── aws-sagemaker-lab/
│   ├── README.md
│   ├── screenshot/
│   └── scripts/
├── cloud-trail-lab/
│   └── README.md
├── ec2-lab/
│   ├── README.md
│   ├── screenshots/
│   └── scripts/
└── montoring _nfarasturuter_Cloudwatch/
    ├── README.md
    ├── configs/
    └── screenshort/
```

## About

These projects are for learning and portfolio demonstration. AWS services and features can incur charges; review the AWS pricing and billing dashboard, and clean up lab resources when finished.

Never commit AWS credentials, private keys, access tokens, or other sensitive information. Review screenshots and logs before publishing to avoid exposing account or personal details.
