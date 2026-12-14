# Boomerangme GoHighLevel Integration: How It Works, Which Plans You Need, and the One Setup Step That Can Mass-Text Your Entire Contact List (Plan Comparison Inside)

The Boomerangme GoHighLevel integration links your Boomerangme agency account to your GoHighLevel agency account, so every GHL subaccount can run a white-label loyalty program without leaving GHL. Your clients get a "Loyalty" menu inside their GHL dashboard, contacts flow from GHL into Boomerangme and get cards issued automatically, and you can run point-based automations from GHL workflows. If you sell GHL SaaS or snapshots to local businesses and want a retention product to bundle in, this is built for you.

This guide covers what the integration actually does, the plans and pricing on both sides, the full setup sequence, the four subaccount sync modes, and the pitfalls, including one that can text every contact in a client's database the moment you flip a switch.

> **Quick pick:** you need a Boomerangme **Agency plan** for your own account (white label, sub-accounts), and each client subaccount you connect must be on the **Business plan**, which starts at **$164/month on annual billing** as of late November 2026. You'll connect either your GHL SaaS plan or your Starter plan, never both at once. Boomerangme runs a 14-day free trial, no credit card required. 👉 [Start your 14-day free trial](https://boomerangme.com?fpr=vipgo)

## What does the Boomerangme GoHighLevel integration actually do?

It puts a loyalty platform inside GHL, at the subaccount level. After setup, each connected subaccount sees a "Loyalty" menu item in GHL. Clicking it opens Boomerangme directly inside GHL with no extra login or confirmation windows, and the client can manage their loyalty cards, customers, and transactions from there. If a GHL subaccount isn't linked yet, the first click on that menu automatically creates and links a Boomerangme subaccount on a free trial.

The contact side is where the real work happens:

- **30+ custom fields** are added to each GHL contact profile, covering point balance, RFM segment, card status, install links, referral links, and more.
- **You can change a customer's point balance directly in GHL.** Edit the balance in the custom field, and it syncs back to Boomerangme.
- **Cards are issued automatically** when GHL contacts are imported into Boomerangme.
- **Notifications run through GHL's own services.** Emails go out via whatever the subaccount already has configured (GHL's internal sender or an external SMTP provider), and SMS goes through Twilio or another connected service. Boomerangme does not supply its own email or SMS channels through this integration.
- **GHL is the single source of truth for contact details.** Name, phone, and email changes in GHL sync to Boomerangme, but edits made on the Boomerangme side get overwritten by GHL data. Plan your data hygiene around that.
- **Workflow automation works both ways.** You can build GHL workflows like awarding birthday points or sending referral links to loyal customers based on RFM segments. The integration also exposes webhooks such as card installed, card balance update, card scanned, and RFM segment changed, so automations can react to loyalty events. Premium webhook actions are available only on the GHL SaaS plan.

There's also a Richie AI angle: prospects found by Richie AI get added as contacts to one designated GHL subaccount (the "CRM Location"). Boomerangme's docs warn you to pick one of your own internal subaccounts here, not a client's live subaccount. If you leave CRM Location unset, no notifications will be sent through it.

## Which plans do you need, and what does it cost?

Two layers. On your side, you run the integration from a Boomerangme agency account, which means the Agency plan, since that's the tier with white label and sub-accounts. On the client side, every subaccount that uses the GHL integration features must be on the **Business plan**, the highest subaccount tier.

All three plans share the same core product: 8 card types (punch, prepaid punch, reward, cashback, membership, gift, coupon, and discount), 111 design templates, a custom card builder, a browser-based scanner app, free push notifications including geo-fenced push, customer segmentation, a referral program, an automation flow builder, analytics, automated reports, an API with webhooks, and 24/7 chat support.

| Plan | Who it fits | What it adds over the shared core | Price |  |
| --- | --- | --- | --- | --- |
| **Business** | A single location (shop, salon, gym, restaurant). This is the tier each GHL-connected client subaccount needs. | Brand design and loyalty rules, 10 promotions, up to 10 locations for geo-fenced messages (about a 330-foot range), 50 manager seats with scanner access | From **$164/mo** on annual billing; up to $199 depending on billing term | [Check Business plan pricing](https://boomerangme.com/pricing?fpr=vipgo) |
| **Agency** | Agencies running loyalty as a SaaS offering for clients | White label, Stripe or PayPal connection, sub-accounts, a prospecting tool | Published at checkout | [See Agency plan details](https://boomerangme.com/pricing?fpr=vipgo) |
| **Franchise** | Chains that want one program across many locations with a chain-wide dashboard | Multi-location management, one-click partner setup, POS integrations | Published at checkout | [View current plan prices](https://boomerangme.com/pricing?fpr=vipgo) |

A note on the price tag: the site displays a "-20%" badge near the plan cards without stating which billing option it applies to, and the direct Business price ranges from $164 to $199 per month depending on how long you commit. Trust the checkout price over the badge, and confirm at checkout whether an annual price is charged once or spread monthly. On the GHL side, remember that integration support exists for both SaaS and Starter plans, but Premium workflow actions are SaaS-only. Boomerangme's own HighLevel landing page currently advertises unlimited sub-accounts, free training sessions, and a 14-day trial with no credit card. 👉 [Compare the plans and current prices](https://boomerangme.com/pricing?fpr=vipgo)

## How to set up the integration, step by step

One detail matters before anything else: **you must start the setup from the original Boomerangme domain, app.boomerangme.cards**, logged into your agency account. Don't attempt it through a white-label domain. The entry point is agency settings → integrations.

1. Log in at app.boomerangme.cards and go to agency settings → integrations.
2. The connection wizard asks which plan you have in GHL: SaaS or Starter. Choose the one you actually use; you cannot connect both at the same time.
3. If you're on the SaaS plan, you'll be redirected to your GHL agency account. Select the **agency account**, not a subaccount, then confirm both settings shown. One of them controls whether the loyalty app is created automatically on all future subaccount integrations. You then return to Boomerangme.
4. Choose your subaccount sync mode (four options, covered below).
5. Set the CRM Location for Richie AI prospects, and decide whether agency notifications to subaccounts should go through that subaccount's configured SMS and email services.
6. Pick the subaccount to integrate. It must be on the Business plan. You'll authorize in GHL and must select the same subaccount there.
7. Select the loyalty card to integrate. From this moment, contact import begins.

One step newer accounts can skip: the custom menu link. Since January 2025, the Loyalty menu appears automatically after integration. If you configured a Custom Menu Link manually in the past, delete it to avoid a duplicate menu item.

## The four sync modes, and which one matches how you onboard clients

Boomerangme gives you four ways to handle subaccount creation, and the right choice depends on where you build client accounts first.

- **NO**: nothing is created automatically. You manually create the subaccount in Boomerangme and in GHL. Fine for a one-off test or fully manual control.
- **2-way**: create a subaccount on either side and it appears on the other, already linked. You only need to assign the loyalty card. Existing GHL subaccounts won't be pulled in automatically, but you can link them manually via the Loyalty menu.
- **Boomerang ⇒ integration**: subaccounts created in Boomerangme are created in GHL at the same time. Existing GHL subaccounts aren't duplicated (matching is done by subaccount email).
- **integration ⇒ Boomerang**: subaccounts created in GHL are created in Boomerangme at the same time, again with email-based deduplication.

The practical rule: if you deploy snapshots and onboard clients in GHL first, as most SaaS-mode agencies do, choose **integration ⇒ Boomerang**. If you build service packages in Boomerangme first and push them into GHL, choose **Boomerang ⇒ integration**. If you genuinely create accounts in both places and want zero manual linking, 2-way is the catch-all.

## The mistakes that cost you (read this before you select a card)

**The mass-messaging trap.** When you select the integration card and enable SMS/Email delivery, every existing contact in that GHL subaccount is immediately imported into Boomerangme, issued the card, and sent an SMS or email with the install link. Not new contacts only. All of them, right away. Boomerangme's own docs describe a test case where a subaccount held 3 clients and all 3 were synced and carded the moment the card was selected. Their recommendation, which is the correct one: run your first integration on a blank test subaccount, verify the messages and fields look right, then roll out to live client accounts.

**Subaccount-level settings decide what clients see.** Three settings apply per subaccount: "Sending data" controls the visibility of the card custom fields on contacts (the fields themselves must be included), "Card delivery channel" controls whether newly carded customers get an install-link notification (choose nothing and none is sent), and the SMS/Email notification toggles route messages through whatever services that GHL subaccount already has connected.

**SaaS and Starter are mutually exclusive.** The wizard forces the choice in step one, and you can't run both connections simultaneously. If you manage a mix of SaaS and Starter clients, this is a real constraint to plan around.

**LC Starter connects differently.** A newer Boomerangme document (dated August 2026) describes "Integration 2.0" for connecting LC Starter: authorization happens once at the agency level, then each subaccount is linked individually by specifying its GHL location and card. Unlike the LeadConnector SaaS mode, LC Starter has no automatic subaccount sync at all, only manual linking.

**Data flows one way for contact details.** GHL wins on name, phone, and email, every time. If someone updates a customer's phone number inside Boomerangme, GHL's version will overwrite it on the next sync. Train your team to make contact edits in GHL.

## The coupon trick most walkthroughs skip

You don't need Boomerangme's coupon card for GHL offers. Connect a reward card instead, configure a welcome bonus in the card settings (say, 500 points), and set the first reward tier's price to exactly 500 points. Every new customer who installs the card automatically receives the bonus and can immediately redeem it for that first reward. Functionally, that's a coupon: the customer installs the card, gets an instant discount, and now has a balance that keeps them coming back. The coupon card version gives a one-time discount and ends there; the reward card version starts a retention loop with the same first impression.

## FAQ

**I'm on a GHL Starter plan, not SaaS. Can I still connect?**
Yes. The wizard's first step asks SaaS or Starter, and the flow differs from the SaaS path (Boomerangme's docs have a separate walkthrough for Starter accounts). The main functional difference on the GHL side is that Premium workflow actions are SaaS-only.

**Which trigger should I use for loyalty workflows in GHL?**
Boomerangme's official GHL workflow tutorial specifies the "Contact changed" trigger. It fires whenever any of the card's custom fields change on a contact, so a workflow can react the moment an install link appears, which signals the card was issued.

**What happens to subaccounts I already have in GHL?**
They are not created in Boomerangme during initial setup. They get created automatically the first time someone clicks the Loyalty menu in that subaccount, or you can link them manually.

**Does the integration need anything special on the notification side?**
No new accounts. It uses the email and SMS services already configured in each GHL subaccount, whether that's GHL's internal sender, an external SMTP provider, or Twilio.

## Before you buy

The cleanest decision path: Boomerangme Agency plan for yourself, Business plan on every client subaccount you connect, sync mode chosen by where you create subaccounts, and a blank test subaccount for your first integration run. On checkout day, three things to confirm: the actual Business plan price at checkout (the advertised badge doesn't specify which billing term it applies to), that each client subaccount you plan to connect is on Business, and which GHL plan you're standardizing on, since SaaS and Starter can't both be connected. The 14-day trial with no credit card means you can run the whole setup on a test subaccount before spending anything. 👉 [Start the free trial and check current prices](https://boomerangme.com/pricing?fpr=vipgo)
