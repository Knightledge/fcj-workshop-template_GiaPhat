---
title: "Project Proposal"
date: 2026-12-24
weight: 2
chapter: false
pre: "<b> 2. </b>"
---

# Fabric Advisor AI – An AI-Powered Fabric Recommendation and Clothing Pattern Advisor for Vietnamese Users

## 1. Executive Summary

FabricAdvisor AI is a web application that integrates artificial intelligence to help consumers, fabric retailers and tailoring businesses select materials appropriate to their needs. Rather than requiring users to have specialist knowledge of textiles, the system allows them to describe their requirements in natural Vietnamese. A user describes what they want in natural Vietnamese (for example: "Mình muốn mua vải để may áo đi làm mùa hè, mặc thoáng mát, giá dưới 200 nghìn").

The system extracts the intent, constraints and preferences, ranks a catalog of fabrics, explains the recommendation in Vietnamese, and shows clothing pattern examples matching the garment type (shirt or pants).

The solution combines a large language model (LLM), Java, business rules and AWS cloud infrastructure.

During the initial research phase, our team considered a serverless architecture. As development, integration and deployment progressed, we selected an architecture using Amazon EC2, Amazon S3, Cloudflare Tunnel and the DeepSeek API to suit the scope and operational needs of the project.

Over the course of 10 weeks, our team completed the development, integration and successful deployment of the application, establishing a foundation for improving data quality, recommendation capabilities and system scalability in the future.

## 2. Problem Statement

### 2.1. What’s the Problem?

Most people who buy fabric or commission clothing in Vietnam do not know technical textile terms. They describe needs in everyday language: "vải mát", "không nhăn", "quần đi làm", "dưới 200 nghìn". Existing fabric catalogs are organized by supplier jargon, price tables or physical shops, so customers must visit several stores, ask staff, and compare manually. At the same time, small tailor shops and fabric sellers struggle to turn a customer's sentence into a short, explainable list of suitable fabrics.

These requirements do not always correspond directly to the product names or technical specifications in fabric catalogues. Users often have to search manually, consult multiple sources of information or rely on the experience of sales assistants.For fabric retailers and small tailoring businesses, translating customer requirements into a shortlist of suitable products can also be time-consuming.These challenges create a need for a system that can understand natural Vietnamese, apply search constraints and make recommendations based on structured data.

### 2.2. The Solution

FabricAdvisor AI addresses this problem through a three-stage processing pipeline.

#### Stage 1 - Intent Extraction

The system uses an LLM to analyse the user's sentence and identify within these category:

- Fabric type.
- Garment type.
- Intended occasion or use.
- Season and weather conditions.
- Preferred characteristics.
- Budget limits.
- Characteristics to exclude.

The result is normalised and validated against a JSON Schema and business rules before it proceeds to the search stage.

#### Stage 2 - Fabric Search and Ranking

The system searches the fabric catalogue, excludes products that do not satisfy mandatory conditions and ranks the suitable results.

| Criterion | Points |
| --- | --- |
| Each matching required characteristic | 10 |
| Each matching preferred characteristic | 3 |
| Budget suitability | up to 5 |
| Price-level suitability | up to 3 |

The system selects up to five results with the highest suitability scores.

#### Stage 3 - Recommendation Analysis

Sends only the top 5 results to the LLM to produce a short Vietnamese explanation, with a deterministic Java fallback for no-match cases. The web front-end displays the top 5 ranked fabrics with prices in VND per meter and scores, a Vietnamese analysis, and clothing pattern images matched from the detected garment type. A "Mua vải ở đây" section provides space for shop links.

### 2.3. Benefits and Return on Investment

#### For consumers

- Simplifies the fabric search process.
- Reduces the need for specialist knowledge.
- Supports product selection according to needs and budget.
- Provides results with clear explanations.

#### For businesses and fabric retailers

- Supports customer consultation.
- Reduces the time spent on manual product searches.
- Creates additional opportunities to connect customers with suppliers.
- Supports the development of online sales channels.

#### For the development team

- Builds experience in integrating AI into a practical application.
- Applies knowledge of AWS, programming and system design.
- Establishes a foundation for continued improvement.

In the future, the project could explore revenue opportunities through advertising, product referrals or partnerships with fabric suppliers.

Return on investment, in terms of revenue and time savings, requires further evaluation using actual usage data.

## 3. Solution Architecture

### 3.1. Architecture Overview

FabricAdvisor AI is designed to separate the user interface, processing services, data catalogue and AI model.

**Frontend access flow:**

User Browser → Cloudflare → Amazon S3 → Web Frontend

**Request processing flow:**

User Browser → Cloudflare Tunnel → Amazon EC2 → Node.js API → Java Backend

The Java Backend performs the following functions:

- Analyses requests through the DeepSeek API.
- Normalises and validates input data.
- Searches the fabric catalogue.
- Scores and ranks results.
- Generates explanations.
- Returns results to the user interface.

AWS Systems Manager Parameter Store supports the management of sensitive configuration information. Amazon CloudWatch supports system monitoring.

![FabricAdvisor AI system architecture](../images/fabricadvisor-architecture.png)

### 3.2. AWS Services Used

| Service | Role |
| --- | --- |
| Amazon EC2 | Runs the Node.js API and Java Backend |
| Amazon S3 | Hosts the static web frontend and image assets |
| Amazon EBS | Provides storage for EC2 |
| Elastic IP | Provides a fixed public IPv4 address |
| AWS IAM | Manages access permissions for AWS resources |
| AWS Systems Manager Parameter Store | Stores configuration and API keys as SecureString parameters |
| Amazon CloudWatch | Monitors the system, logs and alarms |
| Amazon SNS | Sends alert notifications |
| AWS Budgets | Monitors costs and sends budget alerts |

#### External services and technologies integrated with AWS

| Technology | Role |
| --- | --- |
| Cloudflare DNS | Manages the domain name |
| Cloudflare Tunnel | Connects API requests to the server |
| DeepSeek API | Analyses language and generates explanations |
| Java 21 | Processes data and business logic |
| Node.js | Receives API requests and invokes the Java Backend |
| HTML, CSS, JavaScript | Builds the user interface |

### 3.3. Component Design

#### Frontend Layer

Provides a Vietnamese-language input interface and displays recommendations, fabric information, suitability scores and clothing patterns.

#### API Layer

Receives requests from the frontend, passes data to the Java Backend and returns results in JSON format.

#### AI Processing Layer

Analyses natural language, identifies keywords and generates explanations based on search results.

#### Business Logic Layer

Validates data, processes budget constraints, normalises keywords and applies business rules.

#### Data Layer

Manages the fabric catalogue, prices, characteristics and other information used for search and ranking.

#### Security and Monitoring Layer

Manages sensitive configuration information, access permissions, operational logs and cost alerts.

### 3.4. Architecture Evolution

During the initial proposal phase, our team considered a serverless architecture consisting of Amazon CloudFront, Amazon API Gateway, AWS Lambda, Amazon ECR and Amazon DynamoDB.

Following research and deployment, the team adopted an EC2 architecture combined with Amazon S3 and Cloudflare Tunnel for the current version.

Serverless services and expansion options such as Amazon ECS, Amazon Bedrock or AWS Auto Scaling may be explored further as demand grows.

## 4. Technical Implementation

### 4.1. Architecture Overview

FabricAdvisor AI is implemented as a two-tier web application that separates the static frontend from the backend processing service and integrates a dedicated AI recommendation pipeline.

The frontend is hosted on Amazon S3 and delivered through Cloudflare, while the backend operates on an Amazon EC2 instance. Cloudflare Tunnel provides external API connectivity without requiring publicly accessible inbound application ports.

The backend combines a Node.js HTTP server, a Java-based processing pipeline, structured fabric data and the DeepSeek API to deliver recommendations based on natural Vietnamese language.

The architecture is supported by AWS Systems Manager Parameter Store for secrets management, Amazon CloudWatch for monitoring, Amazon SNS for notifications and AWS Budgets for cost management.

### 4.2. Technology Stack

The following technologies were selected to support the development, integration and deployment of FabricAdvisor AI.

| Layer | Technology | Implementation Details |
| --- | --- | --- |
| Frontend | HTML, CSS, Vanilla JavaScript | Static interface and image assets hosted on Amazon S3 and delivered through Cloudflare. |
| Web API | Node.js 22 | HTTP server running on `127.0.0.1:3000`, providing API endpoints, request validation, CORS, concurrency limits and timeouts. |
| Backend | Java 21, Maven | Executable `fabric-advisor.jar` containing the AI processing, validation, search and ranking logic. |
| AI Provider | DeepSeek API | Uses the deepseek-flash model with JSON mode, temperature 0.0, a maximum output of 4,096 tokens and thinking mode disabled. |
| Data Management | JSON, CSV, In-memory SQLite | Stores keyword definitions, sample fabrics and structured information for search and ranking. |
| Cloud Infrastructure | Amazon EC2, Amazon EBS, Elastic IP | Ubuntu 26.04 running on a t3.small instance with an 8 GB gp3 volume. |
| Networking | Cloudflare DNS and Tunnel | Delivers the frontend and provides secure external access to the backend API through outbound tunnel connections. |
| Security | AWS IAM, SSM Parameter Store | Manages permissions and protects sensitive configuration values. |
| Monitoring | Amazon CloudWatch, Amazon SNS, AWS Budgets | Collects logs and metrics, sends notifications and monitors infrastructure costs. |
| Testing | JUnit, Golden-set Evaluation | Supports automated validation, regression testing and evaluation of Vietnamese user requests. |

### 4.3. AI and Extraction Pipeline

FabricAdvisor AI combines large language models with deterministic business rules and structured data processing. Rather than relying entirely on AI-generated recommendations, the system validates extracted information and performs fabric selection independently.

#### Stage 1 – Intent Extraction

The Java CLI sends the Vietnamese user request to the DeepSeek model together with instructions from `prompts/extract-intent.txt`, a JSON Schema and relevant catalogue hints.

The model extracts phrases from the original sentence and classifies them according to their group and role:

- Required characteristics.
- Preferred characteristics.
- Excluded characteristics.
- Requested information.
- Subject of the request.
- Price and budget constraints.

Java verifies that extracted phrases appear in the original sentence and validates the response against the JSON Schema.

If validation fails, the system performs one retry with the validation error. If the response remains invalid, a structured failure response is returned.

#### Stage 2 – Phrase Translation and Normalisation

Extracted phrases are mapped to predefined catalogue identifiers.

The system first checks existing aliases. Unrecognised phrases are grouped and submitted to the language model, which may select an identifier only from the corresponding catalogue group or return no match.

The keyword catalogue contains:

| Catalogue Group | Number of Categories |
| --- | --- |
| Fabric types | 12 |
| Fabric characteristics | 13 |
| Garment types | 13 |
| Occasions | 5 |
| Seasons | 5 |
| Total | 48 |

Each mapping records whether it was produced by an existing alias, the AI model or remained unmapped.

Unrecognised terms are included in `unmapped_terms`, while model-generated and unsuccessful mappings are recorded in `pending-mappings.jsonl` for subsequent review.

Deterministic Java rules then handle negation, duplicate values, Vietnamese price expressions, advice-type constraints and data normalisation.

#### Stage 2 – Fabric Search and Ranking

When the identified advice type is `find_fabric`, the system loads 26 demonstration fabrics from `fabrics.csv` into an in-memory SQLite database.

The database contains fabric information and corresponding characteristics through the fabric and `fabric_tag` tables.

SQL filtering removes fabrics containing excluded tags or prices outside the user's budget.

The remaining fabrics are evaluated using the following scoring mechanism:

| Ranking Criterion | Score |
| --- | --- |
| Each matching required tag | 10 points |
| Each matching preferred tag | 3 points |
| Target-price proximity | Up to 5 points |
| Price-level suitability | 3 points |

When fabrics receive identical scores, the system prioritises the lower price, followed by alphabetical order.

The five highest-ranked results are returned with their scores, matching and missing characteristics, applied filters and explanatory notes.

#### Stage 3 – Recommendation Analysis

When analysis is enabled through `analyze: true`, the `RankingAnalyzer` component sends the original user request and a compact fact sheet containing the five highest-ranked results to DeepSeek.

The AI model generates a short Vietnamese explanation based on the supplied data.

The generated response is checked for unsupported prices and incorrect match counts. If validation fails, the system returns a deterministic Java-generated summary.

Requests with no suitable matches or unsupported advice types receive predefined responses without an additional model call.

This approach helps reduce hallucinations, maintain consistency with the actual catalogue and control token consumption.

### 4.4. Web API and Frontend Implementation

#### Web API

The Node.js server acts as the communication layer between the frontend and the Java processing pipeline.

It provides the following endpoints:

| Endpoint | Purpose |
| --- | --- |
| `/api/health` | Checks API provider configuration and key availability. |
| `/api/demo` | Provides demonstration results using bundled data without external AI calls. |
| `/api/extract` | Processes Vietnamese user requests and returns structured recommendations. |

The server validates the submitted sentence, prepares the corresponding CLI arguments and passes the user input to the Java process through standard input.

To protect system resources and control AI usage, the following operational limits are configured:

| Configuration | Value |
| --- | --- |
| Maximum request body | 20 KB |
| Maximum concurrent Java processes | 2 |
| Java CLI timeout | 90 seconds |
| DeepSeek API timeout | 40 seconds |
| Server binding | `127.0.0.1:3000` |
| Overload response | HTTP 503 |

These timeout settings are intended to reduce the likelihood of requests exceeding the Cloudflare proxy timeout.

CORS is restricted to the application's production frontend domain. Preflight requests return HTTP 204, and CORS headers are included in error responses.

#### Frontend

The frontend is developed using HTML, CSS and Vanilla JavaScript.

Users enter their requirements in Vietnamese, and the application submits a request to:

`https://api.aihoc.ai.vn/api/extract`

The response is processed and displayed through the following interface components:

- Ranked fabric recommendations.
- Fabric prices and suitability scores.
- Matching clothing pattern images.
- Supplier and shop links.
- AI-generated explanations in Vietnamese.

The frontend supports both local development and production deployment by selecting the appropriate API address.

### 4.5. Deployment and Security

#### Application Build

The Java backend is packaged into an executable shaded JAR using Maven.

`mvn -q clean package`

Java source code modifications require rebuilding the JAR, while Node.js modifications can be deployed by updating `server.js`.

#### Amazon EC2 Deployment

The backend is deployed on an Amazon EC2 t3.small instance running Ubuntu 26.04.

The application files are located in:

`/home/ubuntu/fabric-advisor/`

A systemd service manages the Node.js application and provides runtime configuration, including concurrency limits, CORS settings and request timeouts.

The DeepSeek API key is retrieved from AWS Systems Manager Parameter Store during service startup.

#### Amazon S3 Deployment

The static frontend is deployed to the Amazon S3 bucket fabric-advisor.aihoc.ai.vn.

Static website hosting is enabled, with public access restricted to object retrieval.

Only frontend files and required image assets are uploaded using AWS CLI synchronisation.

#### Cloudflare Integration

Cloudflare DNS provides access to the frontend through a proxied CNAME record, with Flexible SSL and HTTPS redirection enabled.

The backend is exposed through a dedicated Cloudflare Tunnel using api.aihoc.ai.vn, which forwards external requests to the local Node.js server.

The EC2 security group restricts SSH access to trusted IP addresses and does not expose inbound HTTP, HTTPS or port 3000.

#### Secrets Management and Access Control

Sensitive credentials are managed through AWS Systems Manager Parameter Store as SecureString parameters.

The EC2 instance uses the `fabric-advisor-ec2-role` IAM role with permissions for:

- AWS Systems Manager operations.
- CloudWatch Agent operations.
- Reading the required DeepSeek API key parameter.

No permanent AWS access keys or DeepSeek API keys are stored on the EC2 instance's disk.

AWS Lambda, API Gateway, CloudFront, Amazon ECR, DynamoDB, MongoDB, Secrets Manager and nginx are not used in the current deployment.

#### Monitoring and Logging

Amazon CloudWatch Agent collects application and Cloudflare Tunnel logs from systemd journald into the `/fabric-advisor/app` log group.

Logs are retained for 14 days.

Four CloudWatch alarms monitor:

- EC2 instance status checks.
- CPU utilisation.
- Memory utilisation.
- Root disk utilisation.

Amazon SNS distributes email notifications, while AWS Budgets monitors monthly infrastructure costs and sends budget alerts.

### 4.6. Testing and Quality Assurance

The project incorporates automated testing, structured evaluation and end-to-end validation to improve system reliability.

| Testing Method | Implementation |
| --- | --- |
| Automated JUnit Tests | 166 test annotations across 22 test classes. |
| Golden-set Evaluation | 38 Vietnamese test sentences with expected JSON fields. |
| Prompt Budget Testing | Validates the maximum supported input against an 8,192-token local context budget. |
| Offline Demonstration | Uses bundled data without external model calls. |
| API Testing | Validates endpoints, CORS, request processing and structured responses. |
| End-to-end Testing | Verifies frontend, backend, AI integration and cloud deployment. |
| Monitoring Validation | Verifies CloudWatch logs, alarms, SNS email and budget notifications. |

The automated test suite covers catalogue validation, price parsing, intent extraction, phrase translation, ranking, mapping review and CLI behaviour.

Golden-set evaluation supports regression testing by comparing extracted fields with expected results and identifying incorrectly translated or unmapped phrases.

The offline demo provides a repeatable way to validate the interface and recommendation pipeline without consuming DeepSeek API tokens.

End-to-end checks were conducted after deployment to verify the operation of the application and its supporting AWS services.

### 4.7. Scalability and Current Limitations

The current architecture is designed for demonstration purposes and low-traffic environments.

A single EC2 t3.small instance with a limit of two concurrent Java processes provides a suitable foundation for the project's current scope.

However, several areas require further development.

| Current Limitation | Future Improvement |
| --- | --- |
| Single EC2 instance | Introduce multiple API replicas or containerised deployment. |
| Two concurrent Java processes | Increase processing capacity based on load testing. |
| Local mapping-review files | Consider shared storage such as Amazon S3 or DynamoDB. |
| Limited advice-type ranking | Extend ranking to fabric comparison and fabric information requests. |
| External LLM dependency | Improve provider resilience and fallback handling. |
| Demonstration fabric catalogue | Expand and validate the dataset. |

Only the `find_fabric` advice type currently supports the complete search and ranking pipeline. Other advice types, including `compare_fabrics` and `ask_fabric_details`, can be extracted but require further ranking support.

Production requests are processed using the external DeepSeek cloud service. Consequently, users should avoid submitting sensitive information without appropriate permission. Local mapping-review files and application logs may also contain user-provided text.

The project does not fine-tune model weights. Instead, continuous improvement is achieved through curated catalogue data, prompt refinement, deterministic business rules, golden-set regression testing and systematic review of unrecognised mappings.

Future scaling options include Application Load Balancer, Amazon ECS Fargate and EC2 Auto Scaling, depending on actual workload, performance requirements and operational costs.

## 5. Timeline & Milestones

The project was carried out over 10 weeks with the collaboration of five team members.

| Week | Main activities | Milestone |
| --- | --- | --- |
| 1 | Form the team and understand each member's skills | Team organisation completed |
| 2 | Research the topic and prepare the proposal | Project topic identified |
| 3 | Create a plan and allocate responsibilities | Project scope agreed |
| 4 | Research AI, AWS and development technologies | Technical approach identified |
| 5 | Research the architecture and components in detail | Implementation prepared |
| 6 | Begin developing the Frontend, Backend and AI system | Basic components developed |
| 7 | Test, refine prompts and resolve defects | Components improved |
| 8 | Integrate the system and conduct end-to-end testing | Application runs locally |
| 9 | Deploy the application to AWS | Deployment completed |
| 10 | Review results and complete documentation and Workshop | Project completed |

### Individual Contribution

During the project, I focused on tasks related to the AI system, including:

- Researching and preparing the initial prompt draft.
- Completing the prompt list and output data fields.
- Supporting the preparation of sample SQLite data.
- Testing and analysing cases in which AI produced inaccurate results.
- Collaborating with other team members during integration.
- Contributing to technical documentation and the project report.

Through these responsibilities, I gained a better understanding of how to combine AI models with business rules and structured data in a practical application.

## 6. Budget Estimation

Estimated monthly cost for a demo workload of about 3,000 searches per month in Asia Pacific (Sydney), ap-southeast-2, in USD. AWS prices assume on-demand usage after any 12-month Free Tier expiry. The current Fabric Advisor deployment uses EC2 + S3 + Cloudflare Tunnel + SSM Parameter Store + DeepSeek API

### 6.1. Infrastructure Costs

| AWS / External Resource | Configuration / Usage | Estimated monthly cost |
| --- | --- | --- |
| Amazon EC2 | t3.small on-demand, 730 hours ($0.0264/hr), Ubuntu 26.04, runs Node.js API and `fabric-advisor.jar` | $19.27 |
| Public IPv4 / Elastic IP | 1 address, 730 hours (~$0.005/hr), used for SSH and outbound Internet | ~$3.65 |
| Amazon EBS | 8 GB gp3 root volume | ~$0.64 |
| Amazon S3 | Static front-end bucket fabric-advisor.aihoc.ai.vn, ~1 MB storage and low request volume | ~$0.05 |
| AWS Systems Manager Parameter Store | 1 SecureString parameter `/fabric-advisor/DEEPSEEK_API_KEY`; standard parameters have no monthly charge (Secrets Manager is not used) | $0.00 |
| Amazon CloudWatch | Log group `/fabric-advisor/app` with 14-day retention, 2 custom metrics, 4 alarms, small log volume | ~$1.00 |
| Amazon SNS | Email notifications for CloudWatch alarms and AWS Budgets | $0.00 |
| AWS Budgets | 1 monthly cost budget with alerts | $0.00 |
| Cloudflare DNS and Tunnel | Free plan; proxied DNS for front-end and outbound tunnel for API (no CloudFront or API Gateway) | $0.00 |
| Total AWS infrastructure |  | ~$24.61/month |
| Domain name (optional) | aihoc.ai.vn at Matbao | ~1.25/month equivalent) |

Account credits may temporarily offset AWS charges in the Billing console, but the gross run-rate of the current deployment is about $24-25/month before DeepSeek usage.

### 6.2. LLM API Costs (DeepSeek)

Fabric Advisor uses deepseek-flash (DeepSeek-V4.1-Flash-1214) with thinking mode disabled. DeepSeek pricing is per 1 million tokens:

| Model | Tier | Input: cache hit | Input: cache miss | Output |
| --- | --- | --- | --- | --- |
| deepseek-flash | Off-peak | $0.003 | $0.15 | $0.60 |
| deepseek-flash | Peak | $0.006 | $0.30 | $1.20 |

Peak hours are 01:00-04:00 and 06:00-10:00 UTC, Monday to Friday, which is 08:00-11:00 and 13:00-17:00 in Vietnam (UTC+7). Weekends and all other hours are off-peak.

Each POST `/api/extract` request with `analyze: true` makes 2-3 DeepSeek calls (intent extraction, optional phrase translation, ranking analysis). Planning estimate: about 7,000 input tokens and 800 output tokens per search, conservative (no cache hits).

| Workload | Off-peak | Peak |
| --- | --- | --- |
| Cost per search | ~$0.00153 | ~$0.00306 |
| 3,000 searches/month | ~$4.59 | ~$9.18 |

With automatic prefix caching and about 50% cache-hit input, the off-peak cost drops to roughly $3.05 per 3,000 searches. Therefore, LLM cost is roughly $3-9 per 3,000 searches/month depending on cache hits and peak-hour usage.

During local development, the code also supports a local llama-server provider, which can reduce LLM cost to zero for development and offline demonstrations; production uses DeepSeek.

### 6.3. Total Estimated Monthly Cost

| Component | Low estimate | High estimate |
| --- | --- | --- |
| AWS infrastructure (EC2, EIP, EBS, S3, CloudWatch, etc.) | $24.61 | $24.61 |
| DeepSeek API (3,000 searches/month) | ~$3.05 (cached off-peak) | ~$9.18 (peak, no cache) |
| Total per month | ~$27.66 | ~$33.79 |
| Estimated 12 months | ~$331.92 | ~$405.48 |
| Domain name (optional, Matbao) | ~$15/year | ~$15/year |

Budget alert: AWS Budgets currently has My Monthly Cost Budget configured at $10/month with alerts at actual 50%, 85%, 100% and forecasted 100% via SNS email.. Note that AWS Budget notifications are alerts, not a hard spending cap. However, enforcing a hard limit requires a Budget Action or service quotas. Also set a separate usage limit in the DeepSeek platform because DeepSeek charges are not part of AWS Budgets.

### 6.4. Scalability Pattern

Current pattern (demo / low traffic): A single EC2 t3.small instance runs `server.js` under systemd and spawns the Java CLI; `MAX_CONCURRENT_REQUESTS=2` caps concurrent requests and returns HTTP 503 when busy. The front-end is static on S3, and Cloudflare Tunnel exposes the API without inbound ports. This is simple and cheap, but capacity is limited by one instance and two concurrent Java processes. Cost is mostly fixed (~$24.61/month AWS) plus variable DeepSeek usage.

| Stage | Pattern | Scaling approach | Cost implication |
| --- | --- | --- | --- |
| 1. Demo (current) | Single EC2 t3.small + S3 + Cloudflare Tunnel | `MAX_CONCURRENT_REQUESTS=2`; vertical resize to t3.medium if CPU/RAM is the bottleneck | ~$24.61/month fixed; t3.medium roughly doubles EC2 compute cost |
| 2. Multiple API replicas | Two or more EC2 instances behind an Application Load Balancer (or Cloudflare Tunnel replicas) | Stateless Node API; move `pending-mappings.jsonl` and shared data to S3 or DynamoDB; health checks and target groups | Approximately linear EC2 cost plus ALB hourly charge; DeepSeek scales per request |
| 3. Managed container scale | Container image (Node + Java jar) on ECS Fargate or EC2 Auto Scaling; S3 + CloudFront/API Gateway optional | Auto Scaling by CPU/requests; shared state in DynamoDB/S3; configuration and secrets in SSM Parameter Store; CloudWatch alarms | Pay-per-use tasks; more moving parts but scales horizontally and removes single-instance downtime |

The main cost driver at scale is DeepSeek token usage rather than AWS compute: 10,000 searches/month adds roughly $10-31/month of DeepSeek cost on top of the fixed EC2 infrastructure, while horizontal scaling adds compute/load-balancer cost only when traffic grows; Scalability problems require further testing.

## 7. Risk Assessment

### 7.1. Risk Matrix

| Risk | Estimated likelihood | Impact |
| --- | --- | --- |
| AI misinterprets user requests | High | High |
| Incomplete data catalogue | High | Medium |
| Incorrect budget-constraint processing | Medium | High |
| DeepSeek API interruption | Medium | High |
| Server overload or failure | Medium | High |
| Costs exceed estimates | Medium | Medium |
| Exposure of configuration information or API keys | Low | High |
| API abuse or prompt injection | Medium | High |

### 7.2. Mitigation Strategies

#### AI accuracy control

- Validate outputs against a JSON Schema.
- Use independent business rules.
- Check results against the actual catalogue.
- Ask users to provide additional information when necessary.

#### Data quality improvement

- Record unrecognised keywords.
- Review data before adding it to the catalogue.
- Improve prompts and classification rules based on testing results.

#### System security

- Manage API keys through Parameter Store.
- Keep API keys out of the frontend source code.
- Apply the principle of least privilege.
- Separate the AI model from the data access layer.
- Limit the amount of sensitive information sent to external AI providers.

#### Cost and performance management

- Monitor the system through CloudWatch.
- Configure budget alerts.
- Limit concurrent requests.
- Optimise resource and token usage.

### 7.3. Contingency Plans

| Situation | Response |
| --- | --- |
| Request cannot be recognised | Ask the user to rephrase it |
| No suitable fabric is found | Provide a clear notification instead of inventing data |
| AI fails to produce a valid explanation | Use a Java rule-based summary when feasible |
| DeepSeek API encounters a failure | Display an error and allow the user to retry |
| Server overload | Limit requests and assess the need for an upgrade |
| Rising costs | Review resources and token usage, and adjust consumption |
| API key exposure | Revoke and rotate the key, and review access logs |

## 8. Expected Outcomes

### 8.1. Technical Improvements:

**Improved AI Extraction Accuracy:** The project includes an offline golden set and `--eval` mode to compare AI output against expected fields. Real failures can be added to the golden set and fixed by updating catalog descriptions, prompts, or deterministic rules. This creates a repeatable regression loop and improves accuracy without retraining or fine-tuning the model, so there is no training-data poisoning risk.

**Better Dataset Quality:** `pending-mappings.jsonl` records phrases the model had to translate or could not map, and `--review` groups repeated or inconsistent phrases and prints catalog entries ready to add. Reviewing these phrases and adding correct ones to `fabric-keywords.json` makes the catalog more comprehensive over time and reduces future model calls. Because the log contains customer sentences, it should stay local and private and be reviewed before sharing.

**Fewer Classification Errors:** JSON schema validation, catalog alias matching, deterministic price extraction, result rules, and a single repair retry catch invalid model output; unaccented sentences and oversized prices are rejected early. Golden-set regression testing and `PromptBudgetTest` help prevent changes from degrading accuracy. This is achieved through prompt, catalog, and test-case tuning rather than model fine-tuning

### 8.2. Long-term Value

**Ethical Dataset Development:** Build a reliable and ethically maintained dataset that supports responsible AI development and reduces the risk of inaccurate or misleading information.

**Improved Search Experience:** Provide users with more accurate and relevant search results, making it easier and faster to find the fabric information they need.

**Adaptability and Scalability:** The pipeline is modular: intent extraction, catalog translation, SQLite search/ranking, and analysis are separated, and the model provider can be switched between DeepSeek and a local llama-server. Fabrics and tags are data-driven through CSV and JSON files, so adding items is straightforward. The current single t3.small EC2 instance with `MAX_CONCURRENT_REQUESTS=2` suits a demo or low traffic; higher traffic requires the documented scaling steps (multiple replicas with shared storage, or ECS Fargate/Auto Scaling).

**Business and Revenue Opportunities:** The result page already has a shop-link area and could support affiliate links, sponsored fabric listings, or supplier partnerships once real links and tracking are added. Monetization is a future opportunity, not a currently implemented billing feature in scope.
