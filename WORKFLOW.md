# Camera timeline

## Architecture

The integration maps Protect events into timeline sensor data. Media requests cross a separate authenticated boundary.

- [custom_components](custom_components)
- [tests](tests)
- [pyproject.toml](pyproject.toml)

## Decision 001 · Verification boundary

Keep frontend event data independent from protected media access. Test unauthorized requests and event ordering with fixtures, without live camera connections.

## Developer checks

Run **Verify** in [Zed tasks](.zed/tasks.json) from this directory. The catalog is the command source. Review the [project constraints](AGENTS.md) before edits. Review changes and context through the Workflow tasks.
