# Unwind for Jira

**Cancel the initiative. Keep its promises.**

Unwind is a Forge app that previews cancelling a Jira initiative before anything changes. Each child item lands in one
lane: **Stop**, **Finish**, **Keep** or **Review**. Work that also serves another live goal is protected, obligations in
linked Confluence pages are found and quoted, and nothing is written until a person approves the exact list.

This page is for support. The app's source code is not here.

## Try it

You need an Atlassian account (the install link asks you to sign in) and a Jira Cloud site with Confluence where you are a site admin. No site? Get a free developer site at https://go.atlassian.com/cloud-dev. A free demo site from the Forge CLI (`forge site provision`) comes with an
initiative to use, **MC-43**, ready-made goals, and Goals already connected to Jira. A brand-new empty site may not have
that connection yet.

1. Open the [install link](https://developer.atlassian.com/console/install/54197cc7-f5e4-47f2-9b1d-398e73f0c1a5?signature=AYABeH6VL3B9jdexHqm%2FyHtWr1UAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBf369B4kcgX%2Bq52Toh3uexQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDO8I2blfeMj9xsPRaQIBEIA7bt7JW3QjPnV7PH6wbG1bV%2F1PN4WHiWk6R4mbJR3hKKjRdXpcoSgK5GsFkA0XeycbAUVL9UBeUFsi48UAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgGYM33WJp3r7egywKr8WQMyAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQM%2FGMeqHH27us4ujP2AgEQgDuLOY%2BUx5YxR4%2BcqqGSe44%2ByRwf%2Fsa%2BZG2RLyFgJ5isWcZdk%2B5vSt%2FiFFI9pmEGYNy2OckalQDTHEbrNwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAQJmlq8t9O9E7rM6Y2t8QVoAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAwMNli0QQDBimOJSYICARCAO1Ny%2BdfKZv9xCnASTjDkEYUFNGBbI8xj5r1JFFOL2YrxPeHqpD16i39cl5MzFAY1IoKu%2FheN6MyJcXPcAgAAAAAMAAAQAAAAAAAAAAAAAAAAAGOnKt99Fb%2B5lZgofqGOfvT%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADI7d6SZitxm3rd3NO3ZVwqAemIDJ0hsrfikMkS333PRlio0MZWDjm1uZXQGLkwKMJ6ziAqPs5sv%2BOmhBC6FwMVhQ0M%3D&product=jira&product=confluence), choose your site and **tick Confluence** (it starts unticked). Press **Install**.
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
