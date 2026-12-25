# SyncChester — Jira Cloud and Azure DevOps sync

SyncChester keeps **Jira Cloud issues and Azure Boards work items in sync in both directions**. Run it on your own Linux server or with Docker Compose. Choose which updates cross project boundaries and preview a transfer before turning on automation.

**[Install SyncChester](https://arcchester.github.io/syncchester/download.en.html)** · [Try the interactive demo](https://arcchester.github.io/syncchester/index.en.html#demo) · [Installation en français](https://arcchester.github.io/syncchester/download.html) · [GitHub release](https://github.com/arcchester/syncchester/releases/tag/v0.5.0)

## SyncChester 0.5.0

Download SyncChester for Linux or Docker. All features are free for internal use under the [license](LICENSE.txt). No subscription or activation key is required. Read the [known security issues](SECURITY.txt) before installing.

[Request a feature](mailto:support@sofentra.com?subject=SyncChester%20%7C%20Feature%20request) · [Contact us for professional support](mailto:support@sofentra.com?subject=SyncChester%20%7C%20Professional%20support)

## How the Jira and Azure DevOps integration works

A support agent labels a Jira issue for engineering. SyncChester creates a linked Azure Boards task. When an engineer closes the task, a status mapping can move the Jira issue to Done. Support can follow progress in Jira while engineering works in Azure DevOps Services.

| What you want to do | How SyncChester handles it |
| --- | --- |
| Start with existing work | Link an issue to a work item and preview the transfer. |
| Create new work automatically | Filter by labels or tags and enable creation in either direction. |
| Choose what to sync | Sync titles and enable two-way updates separately for plain text descriptions, eligible comments, new eligible attachments up to 5 MiB and mapped statuses. |
| Resolve conflicting edits | Review conflicts and transfer history in the web console. Deletions do not propagate. |

Updates run on a schedule. Check project permissions and workflow mappings before sharing content between teams.

## Try the interactive demo

[Open the browser demo](https://arcchester.github.io/syncchester/index.en.html#demo). It uses fictional work items and makes no requests to Jira or Azure DevOps. You can also open the downloaded HTML file offline.

1. Set Jira to **Done** and watch Azure Boards move to **Closed**.
2. Set Azure Boards to **Active** and check that Jira returns to **In progress**.
3. Turn off **Auto-sync**. Choose **Done** in Jira and **New** in Azure Boards. Turn sync back on and choose which change to keep.
4. Select **Reset** to restore the sample.

## Install on Linux or Docker

The [0.5.0 installation guide](https://arcchester.github.io/syncchester/download.en.html#install) covers six packages for AMD64 and ARM64. Use a fresh host and preview your first sync with the built-in sample. Plan upgrades separately for existing installations.

| Environment | Package | Before you start |
| --- | --- | --- |
| Ubuntu Server 24.04 with systemd | Debian package (.deb) | Use sudo for setup and service management. |
| Ubuntu Server 24.04 with systemd | Native archive (.tar.gz) | Extract in a new directory and follow the native installation steps. |
| Linux with Docker Compose v2 and OpenSSL | Docker bundle (.tar.gz) | Keep the installation directory and hidden files. Both application and PostgreSQL images are included. |

You can access the web console from Windows. The server runs on Linux.

### First sync on a new server

1. For Docker, check `docker info` and `docker compose version`. Start a new SSH session after any group change.
2. Choose the format in the [installation guide](https://arcchester.github.io/syncchester/download.en.html#install). Confirm the release key fingerprint independently with the publisher. Run the quick installation command in Bash. It detects the CPU, checks the installer SHA-256 and verifies the signed manifest and selected package.
3. Keep the console on loopback and connect through the SSH tunnel in the guide. Sign in as `admin`, change the initial password and sign in again.
4. In **Your first sync**, preview **DEMO-101**, create one sample Task and compare the titles. Look for **LINKED**. This test runs locally without cloud credentials.
5. Before connecting real projects, back up the database and keep the vault key separately. Use `sudo syncchester backup` for the dedicated Linux cluster on port 55442. For Docker, follow the bundled README to dump the Compose database. Rehearse recovery on an isolated copy.

### Manual installation

Verify the package before setup. The Debian package provides `sudo syncchester setup --check` and `sudo syncchester setup`. For Docker, extract the bundle in a persistent directory and run `./install.sh --check` before `./install.sh`. See the [manual steps and verification commands](https://arcchester.github.io/syncchester/download.en.html#install) for each format.

## Security, licensing and support

Read the [security assessment](SECURITY.txt) and [the original release scan](advisories.csv) before installing SyncChester. The release includes a [third-party source archive](https://github.com/arcchester/syncchester/releases/download/v0.5.0-beta.4/SyncChester-0.5.0-beta.4-third-party.zip) for both architectures. Check its [manifest](https://github.com/arcchester/syncchester/releases/download/v0.5.0-beta.4/SHA256SUMS-third-party) and [detached signature](https://github.com/arcchester/syncchester/releases/download/v0.5.0-beta.4/SHA256SUMS-third-party.asc) with the same release key. Keep this archive alongside the binaries.

SyncChester is proprietary. Sofentra LLC distributes SyncChester under a [free internal use license](LICENSE.txt) that includes production. Redistribution of proprietary binaries is prohibited. [Third-party components](THIRD-PARTY.txt) retain their own terms.

For help with installation, contact [support@sofentra.com](mailto:support@sofentra.com). Please exclude credentials, customer data and logs.
