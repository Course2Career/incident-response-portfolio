# Incident summary for the review

## Incident 1: phishing and data theft (HBL-IR-2027-001)

- **Tuesday 9 March 08:52:** phishing email received by Lewis Grant (accounts).
- **09:13:** malicious attachment opened. Malware installed with persistence.
- **09:31:** a 48 MB archive of `\\hbl-fs01\Finance\Customers` uploaded to an outside file-sharing site.
- **11:24:** ransomware encryption attempt blocked by EDR.
- **11:40:** help desk alerted. Harbourside became aware of a security incident.
- **13:10:** investigation confirmed the upload contained `customer_contacts.xlsx`: names, job titles, work email addresses, mobile phone numbers and delivery addresses for **1,240 contacts** at 900 business customers. Also included: `credit_notes_2026.xlsx`, which lists **37 sole traders** by name with their bank sort code and account number for refunds.
- The data was not encrypted. There is no evidence it has been published yet.

## Incident 2: account compromise (HBL-IR-2027-002)

- **Saturday 27 March 01:12:** password spray from 203.0.113.45. Jordan Wilson's password guessed.
- **01:16:** Jordan approved an MFA push at 1am after several prompts.
- **01:21:** attacker connected to the VPN with Jordan's password (no MFA on the VPN).
- **01:26 to 03:04:** used the `svc_tms` service account to create an admin account on the TMS server, read `customers_full.csv` (the same 1,240 contacts) and clear the security log. 1.2 GB sent out over the VPN.
- **08:30:** Priya Nair saw the overnight alerts. Harbourside became aware.
- Jordan Wilson works in the depot office. They said they approved the prompt "to make the phone stop buzzing".

## Facts about the response

- The cyber insurer was told on 11 March for incident 1 (policy requires 48 hours).
- No one checked whether `svc_tms` was used anywhere else after incident 1.
- The phishing email had also been sent to 14 other staff. 3 clicked the link, none opened the attachment, and 1 reported it.
