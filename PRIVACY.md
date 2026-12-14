# Unwind privacy policy

Last updated: 14 December 2026

Unwind runs entirely on Atlassian's Forge platform. It has no servers of its own and sends no data outside Atlassian's
platform. The developer can't read the content the app stores about your work.

## What Unwind reads

It reads as the person using it, so it sees only what that person can see:

- work items, their links, comments it wrote itself, and their assignees, in Jira;
- goals and their owners, through Atlassian's Teamwork Graph;
- the Confluence pages linked to the initiative and its child items.

## What Unwind stores

Everything is kept in Forge storage, inside your own installation:

| Data | Why | How long |
|---|---|---|
| Obligations and the sentence each was quoted from | To show and confirm them | Until Reset or uninstall |
| What Reader found on each page version | So the same page isn't read by the model twice | Until uninstall |
| Approved writes, and which ones were made | So a retry never writes twice and Reset can undo them | Until Reset or uninstall |
| Atlassian account IDs of people who confirmed or approved something, or whose items the demo borrowed | To show who decided, and to give items back | Until Reset, Remove demo or uninstall |
| Goal names, links and owners, per viewer | To avoid reading them again on each refresh | Under 24 hours |

Once a week Unwind reports the account IDs it stores to Atlassian, as Forge requires. When Atlassian says an account is
closed, Unwind erases that ID from its records.

## AI

Reader uses Anthropic's Claude through Atlassian's Forge LLM service. The text of a linked page is sent to it only when
someone presses **Ask Reader** on that page. Nothing it proposes counts until a person accepts it.

## Sharing and selling

Unwind doesn't sell or share your data, and it has no analytics or advertising. Diagnostic logs can hold error messages
and counts, and the developer can see them in Atlassian's developer console.

## Deletion

Uninstalling the app deletes its storage under Atlassian's retention schedule (28 days at the time of writing). Labels,
comments, Tasks and pages that Unwind created in Jira and Confluence stay, because they belong to your site.

## Contact

Open an issue in this repository. Don't include personal data in it.
