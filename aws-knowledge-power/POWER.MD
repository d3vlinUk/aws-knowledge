---
name: "aws-knowledge"
displayName: "AWS Knowledge"
description: "Access up-to-date AWS documentation, code samples, agent skills, regional availability of AWS APIs and CloudFormation resources, and other official AWS content via the AWS Knowledge MCP Server."
keywords: ["aws", "documentation", "cloud", "infrastructure", "cdk", "cloudformation", "amplify", "serverless", "lambda", "s3", "ec2", "iam", "strands", "agents", "regional-availability"]
author: "Rob Wilson"
---

# AWS Knowledge Power

## Overview

This power connects to the AWS Knowledge MCP Server — a fully managed remote MCP server that provides real-time access to AWS documentation, code samples, agent skills, regional availability information, and other official AWS content.

No AWS account or authentication is required. The server is publicly available and subject to rate limits.

## Capabilities

| Capability | Description |
|------------|-------------|
| **Documentation Search** | Search across all AWS documentation, agent skills, and Strands Agents SDK docs with optional topic-based filtering |
| **Documentation Reading** | Retrieve and convert AWS documentation pages to markdown |
| **Regional Availability** | Check which AWS services, APIs, and CloudFormation resources are available in specific regions |
| **Region Listing** | Get a list of all AWS regions with identifiers and names |
| **Agent Skills** | Retrieve domain-specific expertise packages for AWS tasks like deployment, troubleshooting, security, and optimization |

## Tools

1. **`search_documentation`** — Search across all AWS documentation, agent skills, and Strands Agents SDK docs with optional topic-based filtering for more targeted results
2. **`read_documentation`** — Retrieve and convert AWS documentation and Strands Agents pages to markdown
3. **`list_regions`** — Retrieve a list of all AWS regions, including their identifiers and names
4. **`get_regional_availability`** — Retrieve AWS regional availability information for Services, Features, SDK service APIs and CloudFormation resources
5. **`retrieve_skill`** — Retrieve an AWS agent skill that provides domain-specific expertise, workflows, and step-by-step procedures for AWS tasks

## Knowledge Sources

- AWS Documentation and API references
- What's New posts
- Getting Started guides
- AWS Blog posts
- Architectural references and Well-Architected guidance
- Troubleshooting guides and error solutions
- AWS Amplify documentation
- CDK documentation, CLI guides, constructs, and patterns
- CloudFormation templates and references
- Strands Agents SDK documentation (User Guide, API reference, examples)
- Agent skills for AWS task domains

## Usage

Activate this power when you need to:

- Look up AWS service documentation or API references
- Check regional availability of AWS services, APIs, or CloudFormation resources
- Get best practices for using AWS services
- Find code samples and getting-started guides
- Build applications with AWS Amplify (React, Vue, Angular, React Native, Flutter)
- Write infrastructure-as-code with CDK or CloudFormation
- Build AI agents with the Strands Agents SDK
- Retrieve agent skills for specialized AWS domain tasks

## Best Practices

### Searching Documentation

- Use the `search_documentation` tool with topic-based filtering for more targeted results
- Available topics include: `agent_skills`, `strands_docs`, and general AWS documentation
- For agent skills, search with the `agent_skills` topic, then use `retrieve_skill` with the exact `skill_name` from results

### Regional Availability

- Use `list_regions` first to get valid region identifiers
- Then use `get_regional_availability` to check specific service availability

### Reading Full Documentation

- Use `read_documentation` to get the full markdown content of a documentation page
- Works with AWS docs and Strands Agents SDK pages (strandsagents.com)

## Troubleshooting

### Cannot connect to the server
- Ensure you have public internet access
- The server URL is `https://knowledge-mcp.global.api.aws`
- No authentication is required

### Rate limiting
- The server is subject to rate limits
- If you experience throttling, wait a moment before retrying

## License

This power connects to the AWS Knowledge MCP Server which is subject to the [AWS Site Terms](https://aws.amazon.com/terms/).
