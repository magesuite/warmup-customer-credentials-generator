# MageSuite_WarmupCustomerCredentialsGenerator

## Overview

- Module: `MageSuite_WarmupCustomerCredentialsGenerator`
- Namespace: `MageSuite\WarmupCustomerCredentialsGenerator`
- Package: `creativestyle/magesuite-warmup-customer-credentials-generator`
- GitLab repo: `magesuite/warmup-customer-credentials-generator`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Customer`: customer repository, resource model and metadata used to create the fake accounts
  - `Magento_Store` (not declared): store and website resolution, base URL for the email domain

## Summary

Generates stable, reproducible login credentials (email and password) per store view and customer group for cache warmup crawlers, and lazily creates and confirms the matching fake customer account on first use. Credentials are derived from the store ID, customer group ID, the shop hostname and the installation crypt key, so they never need to be stored. Used by `creativestyle/magesuite-product-tile-warmup` to log its crawler in as each configured customer group.

## Features

### 1. Derived stable credentials

- Entry: `Service/Credentials/DerivedStableCredentialsGenerator.php`, preference for `Service/Credentials/CredentialsProviderInterface.php` in `etc/di.xml` (global)
- Logic:
  - email: `s<storeId>-cg<groupId>+warmup@cache-warmup.<host>`
  - password: `sha1(storeId $$ groupId $$ host $$ crypt/key)`
  - returns a `Service/Credentials/Credentials.php` value object; creates no account by itself
- Gotchas:
  - `<host>` comes from the base URL of the *current* store (`StoreManager::getStore()` without ID), not of the requested `$storeId`; in CLI/cron this is the default store, so all stores share one domain
  - changing that base URL or `crypt/key` (including a key rotation, which appends a key) yields new emails/passwords; new accounts get created and the old ones stay behind
  - throws `ConfigurationMismatchException` when `crypt/key` is empty
  - the interface docblock requires a non-routable or trusted email domain: whoever controls `cache-warmup.<host>` could reset passwords of accounts in privileged customer groups

### 2. Lazy account creation

- Entry: `Service/Credentials/CredentialsProviderLazyCreateDecorator.php` (not registered in di.xml; consumers inject it by class), `Service/Customer/CustomerManager.php`
- Logic:
  - returns `null` for a `null` customer group (guest, no login needed)
  - looks the customer up by email in the store's website; creates it via the customer resource model when missing, then clears `confirmation` so the account can log in without email confirmation
  - fills required fields based on `customer/address/{dob,taxvat,gender}_show` = `req` (fixed DOB, fake tax/VAT number, first gender option) and picks a random prefix from `customer/address/prefix_options` (fallback `Mr.`/`Ms.`)
  - throws `LogicException` for the NOT LOGGED IN group and when the stored email differs from the generated one
- Gotchas:
  - the required-field checks read config at default scope only; a store/website-level "required" setting is not seen and the save may fail
  - accounts are always website-scoped (see the interface docblock for the rationale)
  - only caller found: `MageSuite\ProductTileWarmup\Service\Config\WorkerConfigGenerator` (magesuite-product-tile-warmup), which writes the plain credentials into the warmup worker config

## Tests

- None in the package
