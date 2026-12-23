MFA is on. The account can still be taken over.

Researchers at ZeroBEC have documented Demon Cookies, a new phishing kit that targets Microsoft 365.

How it works:

🔹 A fake Adobe Sign email arrives with a PDF and a calendar invite

🔹 The page shows a "verification code" that Microsoft never issued

🔹 The victim lands on a lookalike Microsoft 365 login

🔹 The attacker captures the signed-in session

The calendar invite is the clever part. Even if you ignore the email, the reminder can put the link in front of you again.

What defenders can do now:

✅ Move high-risk users to phishing-resistant MFA (passkeys or FIDO2)

✅ Require compliant devices through Conditional Access

✅ Hunt for back-to-back sign-ins from unfamiliar IPs

✅ When you purge a phishing email, remove the calendar entry too

✅ Revoke sessions as well as resetting passwords

Credit to ZeroBEC for the research and The Hacker News for the coverage.
