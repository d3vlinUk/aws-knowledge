# Contributing to AWS Knowledge Power

Thank you for your interest in contributing! This document provides guidelines
for contributing to this project.

## How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-change`)
3. Make your changes
4. Commit your changes with a descriptive message
5. Push to your fork and open a Pull Request

## Development Guidelines

- The power's entry point is `aws-knowledge-power/POWER.md` — this contains all agent instructions, metadata, and usage guidance.
- The MCP server configuration lives in `aws-knowledge-power/mcp.json`.
- If adding steering files, place them in `aws-knowledge-power/steering/`.
- Test changes locally by importing the power via Kiro's Powers panel → Import from folder.

## Reporting Issues

- Use GitHub Issues to report bugs or suggest improvements.
- Describe the expected vs. actual behavior.
- Include any relevant error messages or logs.

## Code of Conduct

This project follows the [Amazon Open Source Code of Conduct](https://aws.github.io/code-of-conduct).

## Licensing

See the [LICENSE](LICENSE) file for details. By submitting a pull request, you confirm
that you can use, modify, copy, and redistribute your contribution, under the
terms of your choice.
