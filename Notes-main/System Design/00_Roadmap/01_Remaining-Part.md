# 01. Remaining Part

Tracker for only what is NOT done from [0_RoadMapLearning.md](0_RoadMapLearning.md). The main roadmap is not changed.

Study format for every topic: **Problem, What, Why, How, Real example, Tradeoff**. One topic at a time.

## 1. Now: design problems (Phase 3)

One problem per slot. Learn with the 9-point template, then redo it from a blank page without notes.

| # | Problem | Builds on | Status |
| --- | --- | --- | --- |
| 1 | URL shortener | Estimation, Unique IDs, SQL vs NoSQL, caching | ⬜ |
| 2 | Notification system | Queues, retries, idempotency, Inbox/Outbox | ⬜ |
| 3 | WhatsApp / chat | WebSockets, Kafka, Unique IDs | ⬜ |
| 4 | Netflix / video | CDN, object storage | ⬜ |
| 5 | Rate limiter, news feed, payments | Rate limiting, Redis, idempotency | ⬜ |

## 2. Now: LLD and architecture decisions

Template: requirements, entities, class diagram, key methods, patterns, concurrency, extensions. Write the C# classes.

| # | Problem | Key points | Patterns | Status |
| --- | --- | --- | --- | --- |
| 1 | Parking lot | Spot allocation, fee calculation, entry/exit flow, concurrency | Strategy, Factory, Singleton | ⬜ |
| 2 | Elevator | State machine, scheduling (SCAN), internal vs external requests | State, Strategy, Observer | ⬜ |
| 3 | Splitwise | Split types, balance sheet, simplify debts, settle up | Strategy, Factory, Observer | ⬜ |
| 4 | Monolith vs microservices, ADR | When to split, distributed monolith smell, write 3 ADRs for Case Management | Onion, Clean, DDD | ⬜ |

## 3. Nov 25 to 29: mock designs

Design from a blank page in 45 minutes, no notes. Then compare with notes and write 3 lines: what I missed, what I got wrong, what to remember. Redo the weak ones.

## 4. December: AWS essentials

Most map to things already known, so the work is learning the AWS name for each idea.

| # | Topic | What to know |
| --- | --- | --- |
| 1 | IAM | Users, roles, policies, least privilege |
| 2 | EC2 + Auto Scaling + ELB | ALB vs NLB, scaling policies |
| 3 | VPC | Public/private subnets, security groups vs NACLs, NAT |
| 4 | S3 | Storage classes, pre-signed URLs, versioning, lifecycle |
| 5 | RDS / Aurora | Multi-AZ vs read replicas, backups |
| 6 | DynamoDB | Partition key, GSI, when to choose over SQL |
| 7 | ElastiCache | Redis on AWS, caching patterns |
| 8 | SQS / SNS / EventBridge | Queue vs pub-sub vs event bus |
| 9 | Lambda + API Gateway | Cold starts, limits |
| 10 | ECS / EKS / Fargate | Container options |
| 11 | CloudFront + Route 53 | CDN and DNS |
| 12 | CloudWatch + X-Ray | Logs, metrics, tracing |
| 13 | Cognito | OAuth/OIDC on AWS |
| 14 | Well-Architected | The pillars |
| 15 | Cost basics | On-demand vs reserved vs spot |

## 5. December: AI essentials

| # | Topic | What to know |
| --- | --- | --- |
| 1 | LLM basics | Tokens, context window, temperature, hallucination |
| 2 | Prompt engineering | System prompt, few-shot, structured output |
| 3 | RAG | Embeddings, chunking, retrieval, full flow |
| 4 | Vector databases | pgvector, Pinecone, Azure AI Search |
| 5 | Fine-tuning vs RAG vs prompting | When to use which |
| 6 | Agents and tool use | Function calling, MCP, agent loop |
| 7 | AI in .NET | Semantic Kernel, Azure OpenAI / Bedrock from C# |
| 8 | Evaluation and guardrails | Testing output, prompt injection |
| 9 | Cost, latency, caching | Token cost, prompt caching, model choice |
| 10 | AWS Bedrock | AWS view of the same ideas |

Add one mock design: "RAG chatbot over company documents".

When a topic is finished, update its status here and in [0_RoadMapLearning.md](0_RoadMapLearning.md).
