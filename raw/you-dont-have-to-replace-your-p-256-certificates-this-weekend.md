---
url: https://www.agwa.name/blog/post/you_dont_have_to_replace_your_p-256_certificates_this_weekend
date_fetched: 2026-12-08
---

December 6, 2026

## You Don't Have To Replace Your P-256 Certificates This Weekend

This week we learned that 256-bit elliptic curve cryptography is most likely broken. That includes P-256, the only 256-bit elliptic curve used in publicly-trusted SSL certificates. Consequentially, a lot of people have been replacing their P-256 certificates with P-384 or RSA certificates, including over the weekend.

If you have nothing better to do this weekend than rekey certificates, it doesn't hurt, but it doesn't help either. That's because web browsers will continue to trust P-256 certificate authorities until March 15, 2027.

Breaking a CA's key lets an attacker impersonate any website on the Internet, including sites that use stronger key algorithms than the CA. Given the choice between breaking your P-256 key so they can impersonate your website, and breaking a CA's P-256 key so they can impersonate any website on the Internet (including yours), an attacker will obviously choose the latter.

Such is the bitter reality of public key infrastructure - everyone's security is set by the least secure certificate authority.

After March 15, 2027, it's a different story. With P-256 certificate
authorities distrusted, breaking individual websites' P-256 keys will
be a rational choice for an attacker. **Therefore, your goal is not to
replace all your P-256 certificates today, but to ensure you have no
P-256 certificates that are valid after March 15, 2027.**

The most robust way to achieve your goal is for all of your P-256 certificates to expire before March 15, 2027. Your next renewal should use P-384 or RSA. If you use 90 day certificates, your deadline for action is 90 days before March 15, 2027, or December 15, 2026, a little over a week from now.

If you use longer-lived certificates, you may already have P-256 certificates that expire after March 15, 2027. If so, you will need to revoke those certificates after you replace them. Unfortunately, revocation checking in browsers is not great. Firefox, Apple, and Chrome have systems that monitor certificate revocation lists and push out summaries to clients, but these systems are not nearly as robust as checking the expiration date. Chrome only attempts to enforce revocations with the "keyCompromise" or "privilegeWithdrawn" reason codes, so when you revoke your P-256 certificates, be sure to specify "keyCompromise" as the reason. (SSLMate will now automatically use "keyCompromise" when revoking a P-256 certificate.)

And remember, stay cool. This is not an eMudhra situation, which could be exploited by anyone who could count to four. Attacking P-256 requires counting significantly higher. Not high enough, which is why it has to go, but high enough that browsers would rather trust P-256 CAs for three more months than break lots of websites. Plan to spend resources on discontinuing 256-bit elliptic curves and migrating to post-quantum cryptography over the coming months to year, but don't burn out early by doing work unnecessarily quickly.

### Post a Comment

Your comment will be public. To contact me privately, email me. Please keep your comment polite, on-topic, and comprehensible. Your comment may be held for moderation before being published.

## Comments

## Reader Michael on 2026-12-06 at 18:29:

The curve is (NIST) P-384, not P-386. NIST P-521 and RSA >= 3072 bits is an alternative until post-quantum algorithms (ML-KEM, ML-DSA) are widely supported, which will probably be another while...

Reply

## Andrew Ayer on 2026-12-06 at 19:14:

Thank you for pointing out my typo!

As for larger curves and RSA modulus sizes, it doesn't matter for publicly-trusted certificates because there are 2048 bit RSA and P-384 CAs.

Reply

## Reader Michael on 2026-12-06 at 19:37:

Yes; P-521 or larger than 2048 bits RSA (in a situation where there are valid P-384 and/or 2048 bit RSA) is more useful for situations where one controls the set of valid keys, that is true.

Reply

## Reader Dennis Jackson on 2026-12-06 at 19:20:

I contest lumping Firefox / CRLite in with other browsers' 'not great' revocation checking!

Reply

## Andrew Ayer on 2026-12-06 at 19:33:

It's the best of the bunch, but the CT log ingestion delays (https://finiterealities.net/crl_audit.html) make me sad. Though it's less bad now that there are more static-ct-api logs.

Reply

## Reader Dennis Jackson on 2026-12-06 at 22:18:

As part of another project I was looking at some revocation data via Claude. I counted 267 leaves missing for over 48 hours (as of right now) - out of 2.4 million revocations total. I don't warranty that my sample was complete, but I think it is likely accurate.

So my takeaway is that we're a fair bit closer than that dashboard makes things look. Good to aim for perfection though.

Reply
