# DomainNameAPI integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `domainnameapi`
- Class: `Modules\DomainProviders\Domainnameapi\DomainnameapiRegistrar`
- Installed path: `modules/domain_providers/domainnameapi/DomainnameapiRegistrar.php`

## Capabilities reported to MyBill

- `availability` — check domain availability
- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `sync` — sync expiry and status
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy

## Settings

- `reseller_id` (text), required — Reseller ID. The reseller UUID from your DomainNameAPI panel.
- `api_key` (password), required — API Key
- `api_key_test` (password) — Test (OTE) API Key. Used when Test mode is on. Leave empty to use the live key on the test server.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
