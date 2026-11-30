# Seal Security for GitHub Copilot

**Trusted open source for the AI era.** Open source. Signed, sealed, delivered.

[Seal Security](https://www.seal.security) fixes the exact open-source versions you run. A sealed version is your exact version plus the security patch: the upstream fix, backported to your version and verified against it. No migration, no code changes, no engineering time. Fix vulnerabilities now, and upgrade whenever it fits your roadmap.

AI coding agents struggle with breaking upgrades. With this plugin, Copilot gets the sealed version instead of bumping dependencies and breaking builds. The plugin connects Copilot to Seal's MCP server and adds a skill and a command that tell it how to use it. It works in VS Code, Copilot CLI and the Copilot app.

## What you can do

Without a Seal account:

- Check a lockfile or exact package versions for known vulnerabilities and their CVE IDs.
- Find sealed versions and see which vulnerabilities each one fixes.
- Search Seal's documentation for remediation approaches, coverage and setup.

With a Seal account, you can also:

- List your projects and their vulnerable packages.
- Request fixes for eligible versions that have no sealed version yet.
- Manage sealing rules, scan GitHub repositories, open pull requests that pin sealed versions, and create reports.

Supported package managers include npm, PyPI, Maven, NuGet, Go, RubyGems and Composer.

## Try it

Run the **seal-check-dependencies** command (type `/` in chat to find it) to check the project's lockfiles, or ask Copilot:

- "Our scanner flagged log4j-core 2.14.1, but we can't risk a major-version upgrade before our change freeze. Can we patch it in place?"
- "Find security fixes for requests==2.25.1, urllib3==1.26.4 and jinja2==2.11.2 without disruptive upgrades."
- "We're stuck on AngularJS 1.8.3, which is end of life. What are our options besides rewriting the front end?"
- "Find backported security fixes for the legacy and transitive dependencies in this lockfile."
- "How has our open-source vulnerability backlog in Seal changed over the last 30 days?" (needs sign-in)

## Install

In VS Code, [install Seal Security](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dseal-community%252Fcopilot-plugin%26plugin%3Dseal-security). Agent plugins need the `chat.plugins.enabled` setting.

In Copilot CLI:

```bash
copilot plugin marketplace add seal-community/copilot-plugin
copilot plugin install seal-security@seal-security-plugins
```

## Signing in

The plugin connects to `https://mcp.sealsecurity.io/mcp/copilot`. Package lookups and documentation search work without signing in. The first time Copilot calls a tool that needs your organization's data, it asks you to connect and opens Seal's sign-in page. You sign in with the same account you use for the Seal app.

## What's in this plugin

| Path | Purpose |
|---|---|
| `plugin.json` | Plugin manifest ([Agent Plugins 1.0](https://agent-plugins.org)) |
| `.github/plugin/marketplace.json` | Marketplace entry for `copilot plugin marketplace add` |
| `mcp.json` | Seal's MCP server |
| `skills/check-dependencies/SKILL.md` | How the agent checks dependencies, pins sealed versions and requests fixes |
| `com.github.copilot/commands/seal-check-dependencies.md` | The `seal-check-dependencies` command |
| `assets/logo.svg` | Logo |

## Support

- Documentation: https://docs.sealsecurity.io
- Contact: https://www.seal.security/company/contact
- Privacy policy: https://www.seal.security/privacy-policy
- Terms of use: https://www.seal.security/terms-of-use

## License

[MIT](LICENSE)
