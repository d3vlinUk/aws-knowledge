# AWS Knowledge Power

A [Kiro Power](https://kiro.dev/docs/powers/) that connects to the [AWS Knowledge MCP Server](https://awslabs.github.io/mcp/servers/aws-knowledge-mcp-server) — a fully managed remote MCP server providing real-time access to AWS documentation, code samples, agent skills, regional availability information, and other official AWS content.

## What it does

- Search across all AWS documentation, agent skills, and Strands Agents SDK docs
- Retrieve and convert AWS documentation pages to markdown
- Check regional availability of AWS services, APIs, and CloudFormation resources
- Retrieve domain-specific agent skills for AWS tasks like deployment, troubleshooting, security, and optimization

No AWS account or authentication required. The server is publicly available.

## Package Contents

```
aws-knowledge-power/
├── POWER.md       # Agent instructions, metadata, and usage guidance
└── mcp.json       # Remote MCP server configuration (HTTP transport)
```

## Installation

### From Kiro Powers panel (recommended)

1. Open Kiro → Powers panel → **Add Custom Power**
2. Select **Import power from GitHub**
3. Provide this repository URL

### From local path

1. Clone this repository
2. Open Kiro → Powers panel → **Add Custom Power**
3. Select **Import power from a folder**
4. Point to the `aws-knowledge-power/` directory

## Keywords

`aws` · `documentation` · `cloud` · `infrastructure` · `cdk` · `cloudformation` · `amplify` · `serverless` · `lambda` · `s3` · `ec2` · `iam` · `strands` · `agents` · `regional-availability`

## Tools

| Tool | Description |
|------|-------------|
| `search_documentation` | Search across all AWS documentation, agent skills, and Strands Agents SDK docs with optional topic-based filtering |
| `read_documentation` | Retrieve and convert AWS documentation and Strands Agents pages to markdown |
| `list_regions` | Retrieve a list of all AWS regions, including their identifiers and names |
| `get_regional_availability` | Retrieve AWS regional availability information for Services, Features, SDK service APIs and CloudFormation resources |
| `retrieve_skill` | Retrieve an AWS agent skill that provides domain-specific expertise, workflows, and step-by-step procedures |

## Learn More

- [AWS Knowledge MCP Server documentation](https://awslabs.github.io/mcp/servers/aws-knowledge-mcp-server)
- [Kiro Powers documentation](https://kiro.dev/docs/powers/)
- [Creating custom powers](https://kiro.dev/docs/powers/create/)
- [Installing powers](https://kiro.dev/docs/powers/installation/)

## Security

See [CONTRIBUTING](CONTRIBUTING.md) for more information.

## License

This project is licensed under the Apache-2.0 License. See the [LICENSE](LICENSE) file for details.
