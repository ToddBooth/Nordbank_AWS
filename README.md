# Nordbank on AWS · Serverless incident triage

I built an AI operations desk for a fictional Nordic bank. In a live test, the service reduced **1,570 synthetic log lines to six findings** and quarantined one pattern that contained instructions. The operator received three proposals for review.

[**Compare the three cloud architectures in Claude**](https://claude.ai/artifact/Bk1UCL71pagjhMzh1FpBCm)<br>
[**AWS design, architecture diagram and interactive example**](https://claude.ai/artifact/DPSHjjVFke2gRxdgYUkaLW)

To try the service, choose **Open the AWS demo** in the design. Select **Log triage** and ask “What changed in the logs today?” Use fictional data only. **Rules & excerpts** works without model calls.

## Cloud services and vendors

**Amazon Web Services (AWS) · 7 services.** Five support the running demo and two handle packaging and deployment. The model, Amazon Nova Micro, runs through Amazon Bedrock.

| Area | Count | AWS services |
|---|---:|---|
| API and AI inference | 2 | AWS Lambda, Amazon Bedrock |
| Usage limits, permissions and logging | 3 | Amazon DynamoDB, AWS Identity and Access Management (IAM), Amazon CloudWatch Logs |
| Packaging and deployment | 2 | Amazon S3, AWS CloudFormation |

The Lambda Function URL is part of Lambda. The private S3 bucket stores deployment packages, while the demo reads its synthetic fleet from the package.

## What happens when Bedrock times out?

I separated evidence processing from model generation so the service can still report an incident when generation fails.

1. Python masks secrets, groups repeated events from ten synthetic Linux hosts into seven patterns and quarantines the suspicious pattern.
2. A conditional DynamoDB write reserves an attempt before the service calls Amazon Bedrock. A timeout keeps the reservation because the request may still incur a charge.
3. Amazon Nova Micro explains the screened evidence. Python validates the response structure, cited evidence and severity.
4. If the report is incomplete, the service uses the same evidence to build rule-based findings without a second model call.

In a simulated timeout, two payments patterns pointed to the same change. The planner consolidated the evidence into one rollback proposal for `CHG-1045`, another for `CHG-1048` and a security ticket. All three required human approval.

## How I tested the operator’s view

In the local desk, each finding opens to show its evidence IDs, affected hosts and suggested next step. I tested a delayed reply while the operator changed the policy country. The desk discarded the old evidence and kept the new question. Reconnecting checks service availability without replaying the previous model request.

## What I fixed in the live demo

The first log report omitted the summary and each finding’s next step. I expanded the nested schema and explicitly requested those fields. The live retest returned all six AI findings. I also restricted the public service-desk agent to policy search and made it withhold replies that cite material it never retrieved.

## Architecture and cost controls

- **AWS Lambda** serves the browser and Python API through a Function URL in Stockholm. **IAM** limits what the function can access.
- **Amazon Bedrock** uses an EU inference profile. **DynamoDB** enforces a shared limit of 300 model attempts and 60 AI questions per UTC day. One question can use several attempts.
- **Amazon S3** stores deployment packages in a private bucket. **AWS CloudFormation** defines the stack, and **CloudWatch Logs** retains request diagnostics for seven days.

The December 2026 checks covered all eight sample workflows in both AI and rules modes across multiple runs. I also tested timeouts and quota failures offline with simulated provider responses.

