# SyncChester

**Connect Jira Cloud and Azure Boards on your own infrastructure.**

When support opens a Jira issue, engineering can pick up a linked task in Azure DevOps Services. As the task moves forward, a mapped state change can update Jira. Both teams can follow the work in their own tools.

## Try the interactive demo

Open [index.html](index.html) locally in a browser. Switch between French and English using the language button. The simulation runs offline with fictional tasks and makes no requests to either service.

1. Select **Done** in Jira and watch Azure Boards move to **Closed**.
2. Select **Active** in Azure Boards and check that Jira returns to **In progress**.
3. Turn off **Auto-sync**. Choose **Done** on the left and **New** on the right. Turn it back on and choose which side to keep.
4. Select **Reset** to restore the sample.

## What the beta supports

- Preview a transfer or automate creation in either direction for selected labels and tags.
- Track linked titles and configure two-way updates separately for plain text descriptions, eligible comments, new eligible attachments up to 5 MiB and mapped statuses.
- Review conflicts and transfer history in the web console. Deletions do not propagate.

Actual updates run on a schedule and depend on permissions and compatible workflows. Start with isolated test projects and check that both audiences may see the content you transfer.

## Linux beta 0.5.0-beta.3

[Choose your package and verify its signature](https://arcchester.github.io/syncchester/download.html) before installing. The download guide covers Ubuntu Server 24.04 and Linux Docker hosts, for amd64 and arm64. Use a fresh, isolated system with synthetic data. Windows Server is coming soon.

The Debian package provides `sudo syncchester setup --check` and `sudo syncchester setup`. For Docker, extract the bundle in a persistent directory and run `./install.sh --check` before `./install.sh`. Keep the local console on loopback. Follow the guide for remote access, initial sign-in and verification.

The [third-party ZIP](https://github.com/arcchester/syncchester/releases/download/v0.5.0-beta.3/SyncChester-0.5.0-beta.3-third-party.zip) covers both architectures. Verify its own [manifest](https://github.com/arcchester/syncchester/releases/download/v0.5.0-beta.3/SHA256SUMS-third-party) with the [detached signature](https://github.com/arcchester/syncchester/releases/download/v0.5.0-beta.3/SHA256SUMS-third-party.asc) and the same release key before checking the ZIP. The [download guide](https://arcchester.github.io/syncchester/download.html) includes the verification commands. Keep this source archive available alongside the binaries.

## Availability

SyncChester is proprietary software. This repository contains the product overview, simulation and download guide. Sofentra LLC distributes the Linux and Docker beta under a [free internal use license](LICENSE.txt) that includes production. Redistribution of proprietary binaries is prohibited. Test on an isolated host before relying on this beta. Review the [third-party terms](THIRD-PARTY.txt), [security assessment](SECURITY.txt) and [4 advisories](advisories.csv). For pilot enquiries, contact [support@sofentra.com](mailto:support@sofentra.com). Please exclude credentials, customer data and logs.
