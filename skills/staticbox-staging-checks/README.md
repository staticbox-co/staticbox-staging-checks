# StaticBox Staging Checks skill

Look at a preview deployment in a live Chrome, then have your agent check it for failed assets, broken images, console errors and horizontal overflow, with a screenshot.

## Open your preview, nothing to install

1. Go to the [StaticBox staging page](https://staticbox.co/staging?ref=awesome_skills_preview) and enter your preview's public HTTPS address.
2. Press **Check my preview**. Your browser starts and asks for proof that the site is yours.
3. Press **Open it in this browser now**. Your preview opens, and you can click through it.

This takes no ownership proof, email or card. The browser runs for five minutes. Add your email in it to keep it free for seven days. After that, it's $5 per month.

## Install the skill

### Claude Code

```sh
git clone https://github.com/staticbox-co/staticbox-staging-checks
mkdir -p ~/.claude/skills
cp -r staticbox-staging-checks/skills/staticbox-staging-checks ~/.claude/skills/
claude mcp add --transport http --scope user staticbox-staging https://staticbox.co/staging/mcp
claude mcp login staticbox-staging
```

### Codex

```sh
codex plugin marketplace add staticbox-co/staticbox-staging-checks
codex plugin add staticbox-staging-checks@staticbox-staging
```

### GitHub Copilot CLI

```sh
copilot plugin marketplace add staticbox-co/staticbox-staging-checks
copilot plugin install staticbox-staging-checks@staticbox-staging
```

## Run a check

Start a new session and ask:

> Run the StaticBox staging example. Summarize the HTTP status and browser errors, and attach its screenshot.

The example returns HTTP 200 and a screenshot. To check your own deployment, give the agent its public HTTPS address. The report needs proof that you control the site: a DNS TXT record or a text file, which the skill gives you.
