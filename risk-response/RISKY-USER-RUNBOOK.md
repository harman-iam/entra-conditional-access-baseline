# Risky-User Response Runbook

## Purpose and scope

Use this runbook to contain and recover an Entra ID account when compromise is suspected or confirmed.

Start it when any of these happens:

- A user reports MFA prompts they didn't start
- ID Protection flags a risky user or a risky sign-in
- Sign-in logs show an unfamiliar location or device
- A user approved a prompt they didn't start

Status: tested in a personal lab tenant on November 3–4, 2026, using a test user. It hasn't been used in a production incident.

## 1. Triage

First decide whether the attacker got in, because that sets how far the response goes.

1. Tell the user to deny any prompts they didn't start and report new ones.
2. Ask whether they approved a prompt or entered credentials on a suspicious site.
3. Check the sign-in logs for location, IP address, device, app and result.
4. Classify the case:

| Case | Evidence | Response |
| --- | --- | --- |
| Attempted compromise | Password likely known, but no successful attacker sign-in | Sections 2 and 5, plus the password and session checks in section 3 |
| Confirmed compromise | Successful attacker sign-in, an approved unexpected prompt, or suspicious changes | All sections, and escalate to the security team immediately |
| False positive | The user confirms the activity and the evidence supports them | Record the reason, then dismiss the risk |

Don't dismiss risk until the investigation finds no compromise.

## 2. Containment

Contain confirmed compromises before investigating further. For an attempted compromise, skip the block and reset the password and revoke sessions.

1. Block the user's sign-in.
2. Revoke the user's sessions and refresh tokens.
3. Reset the password, through on-premises Active Directory if the account is synced.
4. Notify the security team and open an incident.

A password reset alone isn't enough, because existing sessions may keep working. Access tokens that were already issued may also stay valid until they expire.

If the portal refuses an action, refresh, retry it, or use another route such as ID Protection > Risky users > Reset password. Don't let a portal problem delay containment. In the lab, the user page refused a reset for a while and then worked; the cause wasn't confirmed.

An admin password reset moved the lab user's risk to Remediated. That doesn't mean the account is safe, so complete the investigation anyway.

## 3. Investigation

Find out how the attacker got in, what they changed and what they accessed. Record what you find before removing anything.

| Question | Where to check |
| --- | --- |
| Where did the sign-in come from, and did it succeed? | Entra sign-in logs |
| What risk was detected? | ID Protection: risky users, risky sign-ins and risk history |
| Were MFA methods, roles or app consents changed? | Entra audit logs and the user's authentication methods |
| Were inbox or forwarding rules created? | Exchange or Microsoft Purview audit logs |
| What data was accessed or downloaded? | Microsoft Purview audit logs |
| Are other accounts affected? | Sign-in logs, searched by the attacker's IP address |
| How did the password or token leak? | Phishing reports and email logs |

## 4. Eradication and recovery

Remove everything the attacker added, then restore access with a method they can't use.

1. Remove malicious MFA methods, inbox and forwarding rules, app consents and role assignments.
2. Verify the user's identity through a trusted channel, not through the compromised account.
3. Unblock sign-in.
4. Issue a short-lived, one-time Temporary Access Pass, choosing one-time when you issue it if the policy default is multi-use. Check that the policy targets a limited group, not all users.
5. Have the user sign in at https://aka.ms/mysecurityinfo and register phishing-resistant MFA.
6. Verify or remove existing methods, and delete any remaining Temporary Access Pass. Require re-register multifactor authentication is on the user's Authentication methods page.
7. Confirm that the user's risk has cleared. Watch sign-ins for new suspicious activity.

## 5. Prevention and closure

Close the incident only after fixing the weakness that allowed it.

- Move users to phishing-resistant MFA, starting with admins.
- Use separate sign-in risk and user risk Conditional Access policies.
- Make sure users register for MFA before risk policies apply to them.
- Record the timeline, root cause, actions taken and follow-up owners.
- Tell the user what happened and how to report suspicious prompts.

## Lab validation

Use only your own tenant and test accounts, and redact screenshots before publishing them. Screenshots for these steps are in this folder; [EVIDENCE.md](../EVIDENCE.md) describes them.

- [x] Build separate sign-in risk and user risk policies in Report-only, and test them with What If, including a break-glass account (0 policies applied)
- [x] Raise the test user's risk: marked confirmed compromised through Microsoft Graph. A real Tor-based detection was skipped by choice, so the risk detection report wasn't tested
- [x] Find the user in the risky users report (Confirmed compromised, High)
- [x] Block sign-in, revoke sessions and reset the password. An admin reset moved the risk to Remediated, risk level None
- [x] Check the audit log: the reset, Disable account and Update StsRefreshToken (session revocation) all appear
- [x] Run persistence checks on methods, applications, sign-ins and audit logs. Inbox rules weren't tested
- [x] Scope Temporary Access Pass from all users to a group, then issue a one-time pass
- [x] Register new methods and sign in successfully: Microsoft Authenticator and a synced passkey in iCloud Keychain, each tested with a fresh sign-in

In production, finish recovery with phishing-resistant MFA where possible.

## Sources

- [Microsoft: Investigate risk](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-investigate-risk)
- [Microsoft: Risk-based access policies](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-policies)
- [Microsoft: Configure risk policies](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
