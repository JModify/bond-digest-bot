# Digest Bot v1.1.3

Digest Bot formats SharePoint news digests in the Bond Staff News layout with a Brisbane-date subject.

- **Automatic.** Digest Bot opens on this tab. Copy the digest email address into SharePoint’s **To** field. In **Other** mode the default is `bondstaffnews@bond.edu.au`. Your configured mail service returns the formatted digest.
- **Manual.** Send the digest to your inbox. In Outlook, choose **More actions → Save as** and drop the `.eml` into Digest Bot. Download the formatted file, open it in Outlook and choose **Forward**. The browser processes the file locally. The download sets the From header to `bondstaffnews@bond.edu.au` and leaves the recipient blank.

Both tabs are public. **Processing Method** controls whether EC2 runs SMTP, the email queue and Amazon SES delivery. **Other** keeps the website available while another service handles the group’s digests.

- [How Digest Bot works](docs/how-it-works.md) shows the two workflows and the automatic delivery flow.
- [Code map](docs/code-map.md) shows which files work together and where to make common changes.
- [Data model](docs/data-model.md) diagrams the two SQLite databases.
- [Opening a saved .eml in new Outlook](https://support.microsoft.com/en-us/outlook/mail/open-eml-msg-and-oft-files-in-new-outlook-and-outlook-on-the-web)

## Deploy and test

Follow the [EC2 setup guide](deploy/EC2.md) to run Service Desk Central and Digest Bot with Docker Compose. Use the [Processing Method guide](deploy/admin.md#switch-the-processing-method) to switch between web-only and EC2 mail processing. See [Enable automatic digests on EC2](deploy/email-delivery.md) for the SMTP, DNS and SES setup that Server mode uses.

The [Service Desk Central administration guide](deploy/admin.md) covers the private email history, resends and EC2 maintenance controls.

Install dependencies with `npm ci` on Node.js 24+. Run `npm start` and open `http://localhost:8080/#manual` to use the manual formatter locally. Run `npm test` to exercise the manual export, HTTP and signed SMTP flow with an in-process mail transport.
