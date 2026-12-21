# SyncChester

**Connect Jira Cloud and Azure Boards on your own infrastructure.**

When support opens a Jira issue, engineering can pick up a linked task in Azure DevOps Services. As the task moves forward, a mapped state change can update Jira. Both teams can follow the work in their own tools.

## Try the interactive demo

Open [index.html](index.html) locally in a browser. Switch between French and English using the language button. The simulation runs offline with fictional tasks and makes no requests to either service.

1. Select **Done** in Jira and watch Azure Boards move to **Closed**.
2. Select **Active** in Azure Boards and check that Jira returns to **In progress**.
3. Turn off **Auto-sync**. Choose **Done** on the left and **New** on the right. Turn it back on and choose which side to keep.
4. Select **Reset** to restore the sample.

## What the private pilot supports

- Preview a transfer or automate creation in either direction for selected labels and tags.
- Track linked titles and configure two-way updates separately for plain text descriptions, eligible comments, new eligible attachments up to 5 MiB and mapped statuses.
- Review conflicts and transfer history in the web console. Deletions do not propagate.

Actual updates run on a schedule and depend on permissions and compatible workflows. Start with isolated test projects and check that both audiences may see the content you transfer.

## Availability

SyncChester is proprietary software in private evaluation. This preview contains a product overview and a browser simulation only. There is no public installer. For pilot enquiries, contact [support@sofentra.com](mailto:support@sofentra.com). Please exclude credentials, customer data and logs.
