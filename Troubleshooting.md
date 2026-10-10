# Troubleshooting & FAQ

## First steps

```bash
jettstui doctor            # check config, dependencies, and credentials
jettstui status            # status of every component
jettstui logs --follow     # tail agent.log (add --level, --session)
jettstui dump              # setup summary to paste into an issue
jettstui debug share       # upload logs and system info for support
```

Logs live in `~/.jettstui/logs/` — `agent.log`, `errors.log`, and `gateway.log`.

## FAQ

**`jettstui` is not found after install.** Open a new terminal so the updated `PATH` loads, or run the setup script again.

**The model list is empty.** Check the API key with `jettstui auth status`, then rerun `jettstui model`.

**Responses stop with a rate-limit error.** Add a second key with `jettstui auth add` or a fallback with `jettstui fallback add`.

**The context got too long.** Run `/compress`, or start fresh with `/new`. `/usage` shows the current size.

**The gateway doesn't answer.** Run `jettstui gateway status`, check `gateway.log`, and make sure your user is paired (`jettstui pairing list`).

**The desktop app can't reach the backend.** Run `jettstui serve` in a terminal to see the error, and `jettstui update` if the app is newer than the runtime.

**`jettstui update` says `'origin/main' is not a commit`, or keeps saying "Already up to date" on an old branch.** Older installs had both bugs. Fix once with the commands under [Updating and uninstalling](Installation#updating-and-uninstalling); later updates work normally.

**`jettstui update` says other JettsTUI processes are running (Windows).** Close the desktop app (including its tray icon) and other JettsTUI terminals, then rerun it. The running backend keeps files locked, so updating anyway would leave a broken install.

**JettsTUI isn't in the Start menu.** Rerun the one-line installer with the desktop app closed; it builds the app and creates the shortcuts. Installs made with `-NoDesktop` skip them.

**Google Antigravity sign-in doesn't finish by itself.** The Antigravity app uses the same local port (51121); close it and retry, or paste the `localhost:51121/...` URL from the browser's address bar.

**SQLite WAL warning.** Run `jettstui update` or `jettstui doctor`; managed installs repair the embedded runtime.

**Where are my old sessions?** `jettstui sessions browse`, or `/resume` inside the TUI.

Still stuck? [Open an issue](https://github.com/Raioshok/JETTS-TUI/issues) with the output of `jettstui dump`.
