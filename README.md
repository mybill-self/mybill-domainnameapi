# DomainNameAPI for MyBill

Reseller registrar by Atak Domain. Register, transfer, renew, nameservers, transfer lock, auth code and WHOIS privacy.

This is the official DomainNameAPI domain registrar for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- DomainNameAPI website: https://www.domainnameapi.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **DomainNameAPI** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the DomainNameAPI credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Reseller ID | text | Yes |
| API Key | password | Yes |
| Test (OTE) API Key | password | No |

- **Reseller ID** — The reseller UUID from your DomainNameAPI panel.
- **Test (OTE) API Key** — Used when Test mode is on. Leave empty to use the live key on the test server.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-domainnameapi/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
