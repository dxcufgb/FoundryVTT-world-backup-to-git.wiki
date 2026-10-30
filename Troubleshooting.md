# Troubleshooting

**The browser never offers to save the admin password.**
It does not trust the self-signed certificate. See [Trusting the Certificate](Trusting-the-Certificate).

**A world shows "Not readable".**
The service user cannot read its folder. On Linux run `sudo ./install.sh --grant-access` (needs the `acl` package), or reinstall with `--run-as <the Foundry user>`. On Windows run `install-service.ps1 -GrantAccess`.

**"the token has not been confirmed yet"**
GitHub has not told the service whose token this is: no network, or a refused token. Run **Test setup** on the admin page's GitHub page; the repository names need the owner.

**"GitHub did not let the token create the repository"**
The token lacks **Administration: Read and write** on all repositories of its account. Give it that, or create `foundry-world-<id>` (private) on GitHub yourself and give the token **Contents: Read and write** on it. See [Create the GitHub Token](Create-the-GitHub-Token).

**A push fails with a file over 100 MB** (GitHub's limit).
Move the big files out of the world folder, or turn the world off. The error text (git's message) is in the Backed up column and in the e-mail.

**"the world is active in Foundry"**
The world is launched and its settings say to wait. Change the rule in the world's cogwheel (or the global one on the Schedule page) to back it up anyway.

**The admin page says "unknown host name".**
The name in the address bar is not one the page accepts (DNS rebinding guard). Add it to `ADMIN_HOSTS` or `ADMIN_PUBLIC_URL` in `env` and restart.

**The first backup ran right after installing.**
That is by design: the most recent slot had not run yet.

**Every backup push is refused after turning on Publish releases.**
The token lacks **Workflows: Read and write** (classic token: the `workflow` scope). See [Installable World Releases](Installable-World-Releases).

**An automatic update run fails with HTTP 403/429.**
GitHub's limit of 60 API requests an hour per IP address without a token is used up; the next run tries again. A token raises that limit; see [Automatic Updates](Automatic-Updates#token-for-updates).
