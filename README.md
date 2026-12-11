# GlobeVerify

Virtual phone numbers and SMS verification codes from more than 150 countries.

GlobeVerify is a browser based platform for receiving one time SMS codes, renting dedicated numbers for longer periods, buying travel eSIM data plans and running private proxies. It works on phones, tablets and desktop browsers, and there is also an Android app.

- Website: https://www.globeverify.com
- Android app: https://play.google.com/store/apps/details?id=com.globeverify.app

## What this repository is

Guides and reference notes for people building on top of GlobeVerify, and for anyone who wants to understand how virtual numbers and OTP delivery actually work before paying for one. There is no application code here.

## Why people use it

- Sign up on services that require a phone number without handing over a personal number.
- Keep the personal number out of databases that later get leaked or sold to marketers.
- Run several accounts or social profiles on one device.
- Receive codes in countries where a local SIM is not available.
- Avoid roaming charges when travelling.

## Services

### One time SMS verification

A temporary real number used to pass a single OTP check. The user picks a country and a service, buys the number, pastes it into the app being set up, and the code appears live on the dashboard within seconds.

Coverage includes messaging, social, email and payment services: WhatsApp, Telegram, Google and Gmail, TikTok, Instagram, ChatGPT, PayPal and many others.

### Cheap numbers

A discounted section of the same workflow for high volume everyday services, with the same delivery and refund terms at lower rates.

### Long term rentals

A dedicated number rented for 1, 7, 15 or 30 days. Everything sent to that number during the period arrives in a private inbox on the dashboard. Rentals can be extended before they expire so the same number is kept.

Typical uses: keeping an account reachable months after signup, receiving repeated codes, business lines, and social media management for clients.

### Free public numbers

A community section with public temporary numbers and publicly visible incoming messages. Useful for seeing how the flow works before funding a wallet.

### Travel eSIM data plans

Digital SIM profiles for 4G and 5G data in more than 100 countries. After payment a QR code is shown on screen, the user scans it with the phone camera, and the profile installs. No physical SIM and no airport roaming plan.

Plans are sold in common data sizes from 1GB to 10GB and above, priced per destination.

### Private proxies

Residential and datacenter proxies over HTTP and SOCKS5, used for private browsing, running multiple accounts without IP collisions and reaching region restricted services.

## The refund rule

If a number does not receive an SMS, or the timer on the order expires, the order cancels itself and the full amount returns to the wallet automatically. Nothing is kept for an order that produced no code.

## Payments

- Nigerian users pay in Naira through bank transfer and cards, processed by Monnify, Korapay and Paystack.
- International users pay in US Dollars with cryptocurrency (USDT, Bitcoin, Solana, Tron and others) or cards.

Wallet funds are available immediately after payment.

## Developers and resellers

- A REST API allows buying numbers, polling for SMS codes and checking wallet balance from inside your own software, bot or app.
- A white label programme lets a business run its own virtual number service on GlobeVerify infrastructure under its own brand and domain.

## Support inside the dashboard

- An AI assistant available at any hour.
- A human support ticket system.
- Live audio call support for complicated issues.
- Browser push notifications so a code is announced even when the tab is in the background.
- A Telegram bot for alerts and quick account checks.
- A referral programme that pays a percentage of every purchase made by people you invite.

## Notes for people evaluating a provider

1. Check whether the numbers are non VoIP. Some services refuse VoIP ranges.
2. Check what happens on failure. A provider that keeps the money after a missed SMS is telling you something.
3. Check the country list against the services you actually need, not just the headline number of countries.
4. Check whether the same number can be rented again later if you need long term access.
5. Check how codes are delivered. A dashboard that updates live beats one that needs a manual refresh.

## Links

- Platform: https://www.globeverify.com
- Android app: https://play.google.com/store/apps/details?id=com.globeverify.app
- Organisation: https://github.com/MARSWALLET
