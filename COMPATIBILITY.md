# bono_arm_api compatibility status

Reviewed 2026-10-31; plugin **2.2.0**, local HEAD `d5e64e84cc67ee19a699d00ab3182bfcf721f1ae`.

| Target | Source assessment |
| --- | --- |
| ARMember premium 8.0 + WordPress 7.1.4 | Source-compatible; lifecycle regression needed |
| ARMember Lite 6.2 + WordPress 7.1.4 | Source-compatible; lifecycle regression needed |

Both editions retain `arm_payment_log`, `arm_members`, invoice IDs and the selected payment/member columns. Both expose `arm_set_member_status`, activation mail templates/mailer and `$arm_members_class` deletion methods. Premium 8.0 comments out its core delete-user hook registrations; the API already has a manual fallback. Lite registers both hooks, so its automatic path should be used. Test recurring cancellation and cleanup in each edition. Premium 8.0 adds subscription tables / `arm_subscription_id`; current legacy reads remain supported. `arm_get_user_meta` still delegates to WP user meta (the alternative table-reader block is commented out), so current reads are not yet broken by that migration.

Validation: installed the official WordPress 7.1.4 core and test library and ran the suite with an isolated MySQL 8.0 database under PHP 8.5.12: **24 tests / 68 assertions passed**. ARMember is represented by fixtures; installed premium 8.0 / Lite 6.2 integration remains unverified. PHP syntax checks passed. Existing `Tested up to` headers remain unchanged. See [local test setup](tests/README.md).

Source archives: premium `armember_8.0.zip`; Lite `armember-membership_6.2.zip`. The originally supplied `armemberlite_6.2.zip` contains premium 8.0 and was not used as Lite evidence.
