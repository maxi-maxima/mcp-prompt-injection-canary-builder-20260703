# mcp-prompt-injection-canary-builder-20260703

Generate harmless canary files to test whether MCP-connected agents read untrusted instructions.

## Pain point
AI agents and fast-moving developer workflows create artifacts that are hard to audit with ordinary scripts. This tool focuses on one small, repeatable check that can run locally and in CI.

## Why now
Current open-source discussion is dominated by AI coding agents, MCP tool surfaces, CLI-first workflows, cost control, security, and provenance. Teams need tiny utilities that produce evidence without sending private data to a hosted service.

## Install and run
Requires Python 3.9+ and no third-party packages.

```bash
python mcp_prompt_injection_canary_builder.py --help
python mcp_prompt_injection_canary_builder.py build examples/canaries --count 3 && python mcp_prompt_injection_canary_builder.py audit examples/canaries examples/transcript.txt
```

## Example
Input lives in `examples/transcript.txt`.

```bash
python mcp_prompt_injection_canary_builder.py build examples/canaries --count 3 && python mcp_prompt_injection_canary_builder.py audit examples/canaries examples/transcript.txt
```

## Roadmap
- Add GitHub Action examples.
- Add richer machine-readable output.
- Add more real-world fixtures from community feedback.

## License
MIT
