# Changelog

## 0.1.3 (2026-12-12)

- Updated Laravel and plain PHP webhook examples to record a verified payment and its event together, with manual review for order conflicts.
- Added shared tests for USD to KHR conversion, list responses and a late approval after a monitoring gap.

## 0.1.2 (2026-11-19)

- Package details only: the source moved to github.com/khqrpay-dev/khqrpay-php (the old address redirects), the package’s homepage is its Laravel guide, and its keywords name what it does (riel, payment gateway) and no longer list WooCommerce. No code changes.

## 0.1.1 (2026-11-04)

- README: one idempotency key per checkout attempt, not per order, and the Laravel and plain PHP webhook examples skip test events.

## 0.1.0 (2026-11-04)

- First release: payments (create, retrieve, list, simulate), usage, webhook signature checks, and a `transport` option for hosts with their own HTTP layer.
