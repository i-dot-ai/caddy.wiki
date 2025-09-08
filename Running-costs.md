## Caddy resources

For caddy, we generally include gov-ai-client in the cost and architecture descriptions to more accurately reflect the system in a production deployment.

A diagram that shows the layout can be found [here](https://github.com/i-dot-ai/caddy/blob/main/model/aws_architecture.jpg)

![architecture diagram](https://github.com/i-dot-ai/caddy/blob/main/model/aws_architecture.jpg?raw=true)

We host our services on AWS, and track LLM costs via LiteLLM.

The following services in AWS are used:

- Opensearch - Vector storage
- RDS - Persistent database storage
- ALB - Load balancing requests
- WAF - Firewall security
- KMS - Encryption key management
- S3 - Uploading file blob storage
- Secrets manager - Secrets manager for deployed containers
- Backup - RDS backups
- Cloudwatch - Logging and alerts
- SNS - Alerts forwarding to slack for team notifications

## Running costs

The total cost for these services is ~£1850/mo, with a very large proportion of this being solely Opensearch. This can be reduced by removing Opensearch in favour of something like Postgres semantic search.

A small cost of roughly £1/mo during testing was used for LLM calls to both openai and claude, travelling via LiteLLM for token cost aggregation. This is the cost for around 40 users, so this will scale with however many end-users required.

