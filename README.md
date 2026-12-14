# Unwind for Jira

**Cancel the initiative. Keep its promises.**

Unwind is a Forge app that previews cancelling a Jira initiative before anything changes. Each child item lands in one
lane: **Stop**, **Finish**, **Keep** or **Review**. Work that also serves another live goal is protected, obligations in
linked Confluence pages are found and quoted, and nothing is written until a person approves the exact list.

This page is for support. The app's source code is not here.

## Try it

You need a Jira Cloud site with Confluence. A free demo site from the Forge CLI (`forge site provision`) comes with an
initiative to use, **MC-43**, ready-made goals, and Goals already connected to Jira. A brand-new empty site may not have
that connection yet.

1. Open the install link, choose your site and **tick Confluence** (it starts unticked). Press **Install**.
2. Link two goals, each in the work item's **Goals** field: one on the initiative (**MC-43**) and a **different** one on
   one open child item (**MC-44**). On your own site, use any initiative with at least three open child items. Teamwork
   Graph needs about two minutes to show both.
3. On the initiative, choose **Unwind** from the app actions under the work item's title. The panel stays on that item.
4. Press **Set up demo**. It links three fictional Confluence pages and assigns up to four open items to you, so you can
   play their owner. You need Edit Issues permission on the project.
5. Guardian vetoes stopping the child item that serves the other goal. If the panel still asks for a goal, wait a minute
   and press **Refresh**.
6. Review each page, press **Ask Reader**, and accept or reject what it proposes.
7. Confirm your items, then approve the list of writes.

**Reset** undoes every write Unwind made. **Remove demo** gives the items back to their owners and unlinks the demo
pages. The pages themselves stay in Confluence; delete them there if you want.

## Known limits

- Teamwork Graph can take about two minutes to show a new goal link. When it is busy, Unwind reads the links from Jira's
  Goals field instead and says so.
- Pages on another Atlassian site can't be read, so the items linked to them stay in Review.
- Reader is limited to 100 model calls per installation. You can always add an obligation by hand.

## Help

Open an issue in this repository. Don't include private data from your site.

[Privacy policy](PRIVACY.md)
