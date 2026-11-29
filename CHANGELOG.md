# Changelog

## [Unreleased] — from b5cfc1c to d8cc4d3 (2026-11-29)

### Changed
- The "Coupon Managers" group is now created on its own, without also creating a default "Coupon Manager" member account with an auto-generated email address.
- Dependencies on the Sunnysideup ecommerce and ecommerce discount coupon modules now point at their `5.x-dev` branches, aligning the module with Silverstripe 5.

### Removed
- The `manager_email` configuration option, and the logic that built a default `coupons@<your-domain>` address, no longer exist. They were only used to create the default manager member.

### Fixed
- Saving a coupon option when no user is logged in (for example during scripts, tasks or imports) no longer errors; the "created by" field is simply left empty.

### Dependencies
- `sunnysideup/ecommerce`: constraint changed from `*` to `5.x-dev`.
- `sunnysideup/ecommerce_discount_coupon`: constraint changed from `dev-master` to `5.x-dev`.
- No major version bumps are recorded in a lock delta; the constraints now track the 5.x development branches.

### ⚠️ Review carefully
- **User accounts / permissions:** the group setup no longer creates a "Coupon Manager" member. Sites that relied on that automatically created account (or on `manager_email` config) will no longer get it. Existing accounts are not removed by this change, but check that anyone needing coupon access is assigned to the "Coupon Managers" group.
- **Removed configuration:** any project config setting `QuickCouponOption.manager_email` will now be ignored.
- **Dependency constraints:** both ecommerce packages are on `-dev` branches (with `minimum-stability: dev`), so installs may pull in unreleased code.
- This relies on `PermissionProviderFactory::CreateGroup()` being available in the installed version of the ecommerce dependency.
