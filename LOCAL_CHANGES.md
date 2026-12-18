# Local changes register

How this install differs from stock OpenEMR. Each change is one `LOCAL:` commit on `main`.
`upstream` holds the untouched release packages (tag `upstream-X.Y.Z`).

- To list our changes: `git log --oneline upstream..main`
- On upgrade, re-check every entry: drop it if upstream fixed it, or adapt it if the code moved.
- Plan: `C:\work\upgrade\openemr-upgrade-plan.md` (on the Hyper-V host).
- This file is not served by Apache (`/etc/apache2/conf-available/deny-vcs.conf`).

Based on: **OpenEMR 8.5.0** (`upstream-8.5.0`)

---

## 1. Patient card: forceAlwaysOpen cards always render expanded

| | |
|---|---|
| Commit | `44c03ffe` (originally `0a22c33`, reworded to the `LOCAL:` prefix) |
| Date | 2026-11-25 |
| Files | `templates/patient/card/card_base.html.twig` |
| Why | The Billing card stayed collapsed: the global `force_billing_widget_open=1` conflicted with the user default `billing_ps_expand=0`. Cards with `forceAlwaysOpen` now always render `collapse show`, and the title link does nothing. |
| Upstream? | Not reported. It's a small, general bug fix and a good candidate for an upstream PR. |
| Drop when | Upstream fixes the forceAlwaysOpen / user-setting conflict. |
| Upgrade risk | Low. One template with a 2-line diff. Conflicts only if upstream edits `card_base.html.twig`. |

## 2. Checkout receipt: the clinic's 5.0.0 layout, with logo

| | |
|---|---|
| Commit | `7fa5e41b` (layout); a follow-up commit (body 50% larger) |
| Date | 2026-12-15; follow-up 2026-12-18 |
| Files | `interface/patient_file/pos_checkout_normal.php` (`normal_generate_receipt()` only), `public/images/local/receipt-logo.png` (new) |
| Why | Client request. The 8.5.0 receipt dropped the clinic header. This restores the format the clinic used on 5.0.0: the centered clinic header (from the Primary Business Entity facility), "Receipt Generated", the patient's name and address, and a plain Date / Description / Total table, with the clinic logo added. Payment lines show the **actual payment date** (`ar_session.check_date`, else `ar_activity.post_time`) instead of the service date. **2026-12-18 follow-up (client request):** everything below the header (`.receipt-body`: the patient block and the table) is 50% larger, with text 15px → 22.5px, the table 720px → 1080px wide, and spacing scaled to match. The header keeps its size, everything stays centered, and in print the receipt fills the page width. |
| Upstream? | No. This is clinic-specific branding and layout. The payment-date fix could be offered upstream separately. |
| Drop when | Never (local customization). |
| Upgrade risk | **Medium.** The receipt function's HTML was rewritten, so any upstream change to `normal_generate_receipt()` will conflict. When resolving, take upstream's new logic and re-apply our layout. Check the totals against stock afterwards. |
| Test | Test Patient (pid 8404), encounter 73479: Total Charges $126.05, payment dated 12/14/2026, Balance Due $116.05. Check both the default and the "Show Details" views, and print once. It should fit one Letter page, with the header at normal size and the body at 1.5×. |

---

## Configuration outside git (not in this repo, so check after any upgrade or rebuild)
- `/etc/apache2/conf-available/deny-vcs.conf`: returns 404 for `.git*` and `LOCAL_CHANGES.md`.
- OpenEMR globals: Time Zone = `America/Cayman` (set 2026-12-15). Primary Business Entity = facility #3.
- Ubuntu time zone: `America/Cayman`.
