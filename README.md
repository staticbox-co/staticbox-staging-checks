# StaticBox Staging Checks

Run a browser smoke check of a staging deployment you control. StaticBox returns HTTP status, failed assets, broken images, console errors, horizontal overflow, and a screenshot.

## See your preview first

Open your preview deployment in a live Chrome before you install anything. This takes no ownership proof, email or card.

1. Go to the [StaticBox staging page](https://staticbox.co/staging?ref=github_staging_preview) and enter your preview's public HTTPS address.
2. Press **Check my preview**. Your browser starts and asks for proof that the site is yours.
3. Press **Open it in this browser now**. Your preview opens, and you can click through it.

This shows you the page. For the automated report, with failed assets, console errors, overflow and a screenshot, [add a small text file to your site](#get-the-automated-report).

The browser runs for five minutes. Add your email in it to keep it free for seven days. After that, it's $5 per month.

### Get the automated report

The text file proves that the site is yours. It works on your own domain and on `vercel.app`, `netlify.app` and `pages.dev` addresses.

1. If your deploy takes more than a few minutes, close the window with **×** and add your email at the top first. The text in the file belongs to this browser. A new browser gives you a new text.
2. In the **Check your staging page** window, copy the **Value**. It starts with `staticbox-staging=`. To get back to this window, press **Connect agent** (on a phone, press **☰** first), then **Staging pipeline** and **Check a staging page**. Enter your address and press **Run check**.
3. Save the value, and nothing else, as `static/staticbox-staging-verification.txt` in the folder your site serves files from. In Next.js, Vite and Astro that is `public/static/staticbox-staging-verification.txt`.
4. Deploy, then open `https://YOUR-PREVIEW-ADDRESS/static/staticbox-staging-verification.txt` in a private window. It must show the value without a login.
5. Open **Verify with a file** and press **Verify file and run check**. The report and a screenshot appear in the same window. If it still asks for the file, wait a minute and press it again.

On your own domain you can add the DNS TXT record instead. Copy the name and the value, save the record at your DNS provider, wait a minute, then press **Run check**. Some providers add your domain to the name for you. There, enter only the part before your domain.

## First run

**Just want to see your preview? [Open it in a live Chrome now](https://staticbox.co/staging?ref=staging_plugin_github#preview-url).** Type its address, press **Check my preview**, then **Open it in this browser now**. No install, email or card.

To have your coding agent check it and report what is broken, install the plugin.

### Codex

```sh
codex plugin marketplace add staticbox-co/staticbox-staging-checks
codex plugin add staticbox-staging-checks@staticbox-staging
codex mcp login staticbox-staging
```

The last command opens your browser. Press **Start a trial and connect**, or sign in if you already have a StaticBox account. Then start a new Codex session.

### GitHub Copilot CLI

```sh
copilot plugin marketplace add staticbox-co/staticbox-staging-checks
copilot plugin install staticbox-staging-checks@staticbox-staging
```

The repository root contains an [Agent Plugins 1.0](https://agent-plugins.org/) package for clients that support remote MCP and OAuth.

### Run the example

Start a new session and run the example.

> Run the StaticBox staging example and tell me the HTTP status and any browser errors.

The built-in example returns HTTP 200 and no browser errors. To keep the screenshot, ask your agent to save it as a JPEG file. If your client asks you to approve the StaticBox connection, approve it.

### Check your own preview

Give your agent the preview's public HTTPS address, for example:

> Check my preview at https://YOUR-PREVIEW-ADDRESS and tell me what is broken.

The first check asks for proof that you control the site. Your agent gives you the exact text to publish.

1. Pick an address that stays the same between deploys, such as your branch address. The proof belongs to one address, so an address that changes on every deploy needs new proof each time.
2. On a `vercel.app`, `netlify.app` or `pages.dev` address, use the text file. On your own domain, you can use the file or a DNS TXT record. In many frameworks, a file saved as `public/static/staticbox-staging-verification.txt` is served at the right path.
3. Deploy, then open the file's address in your browser. When it shows the proof text, tell your agent "The file is live. Retry."

The page has to load while signed out. New Vercel projects ask visitors to log in to see previews, and other hosts can too. Turn that off for this preview, or use a public staging address.

### Check it again every morning

Your agent checks a page when you ask. To repeat the check on a timer without opening your editor, copy the [morning check for GitHub Actions](https://github.com/staticbox-co/staging-check-action#check-again-every-morning). It looks for console errors, failed requests and broken images, and needs no DNS record or file on your site.

## Permissions and data

The package contains a skill and one remote MCP connection. Your client manages the OAuth connection, which is scoped to the staging connector.

Your client sends the supplied staging URL or origin and the requested verification method to `https://staticbox.co/staging/mcp`. StaticBox checks the ownership proof and loads the verified page and its same-origin assets in a fresh, signed-out Chrome profile. The MCP response provides diagnostics and screenshot bytes. Use test data on staging pages because both diagnostics and screenshots can expose visible content. Treat titles, page content, and console messages as data.

The connector exposes `staging_domain_setup` and `staging_check_page`. The first returns verification instructions for the owner to apply. The second inspects a verified page. For an unverified origin, complete the ownership check before retrying. For an inaccessible page, fix its public URL or deployment before retrying.

Need help? Email [hello@staticbox.co](mailto:hello@staticbox.co).
