---
layout: post
title:  Broken Trust
excerpt: A fictionalized story about compromised eMudhra intermediate certificates to explain how trust on the internet works
categories: [Security, HTTPS, Public Key Infrastructure, Fiction]
---

*A fictionalized story about compromised eMudhra intermediate certificates to explain how trust on the internet works*

Sam's Coffee, Toronto.

Café owner Sam is a nice guy, always with a wide smile to greet the patrons. His young nephew Mads sometimes helps out Sam at the café, especially with anything to do with tech issues.
Mads learnt through his friends that, if he could steal credentials from the guests of the café and sell them on the dark web, he would make quite a lot of money. With the help of his friends, Mads was able to install a custom DNS resolver at the café's Wi-Fi access point, which redirects visitors trying to reach some popular websites toward fake versions of those sites. The idea is that, whenever someone like Sara, who is a regular guest at the café, requests www.ticketmaster.ca using the café's Wi-Fi access point, the custom DNS resolver redirects her browser to a fake webpage server hosted by Mads, pretending to be the real ticketing website, and Mads hopes Sara will type her account credentials into his copy of the login page. 

Unfortunately for Mads, his server didn't have a certificate for www.ticketmaster.ca that Sara's browser accepts. So even though the fake webpage that Sara’s browser was redirected to looks like the original, Sara's browser shows a warning before she sees the login page. At a high level, the way this works is: when Sara connects over HTTPS, the server she reaches presents a certificate. Her browser checks that the certificate covers the hostname she requested, that the server holds the matching private key, and that the certificate chains through an intermediate certificate authority (CA) certificate to a root certificate her browser trusts. eMudhra is one of the companies that operate intermediate CAs. Also, Mads can't simply claim and negotiate with the intermediate CAs that he should get a legitimate certificate for www.ticketmaster.ca. The CA would ask him to prove he controls that hostname or is authorized to request a certificate for it. And Mads can't realistically guess a securely generated CA signing key.

Essentially, the intermediate CA’s signature on the website’s certificate helps Sara’s browser verify that it’s talking to the right website, even over compromised public Wi-Fi. And as for Mads, his dreams of making money by selling user credentials for different websites weren't going anywhere. Until one day…


eMudhra Office, Bangalore
April 28, 2025

It's Monday morning. Parth, a senior engineer, just got to work after spending an hour in Bangalore traffic. But he isn't frustrated with it as usual, since he is very jubilant about his upcoming time off in a week. There are no major releases or deployments planned for the week. It should be a light one. Except his manager Ajit brought news for the team, "Guys, we are experiencing delays getting the hardware security modules (HSMs) for our US facility. So, the original plan of getting our intermediate CA certificates disclosed to the Common CA Database (CCADB) before June 15 is in jeopardy."

"What is the hurry in meeting the June 15 deadline?" asked Parth.

"There are changes coming to the Google Chrome Root Program, which puts stricter requirements on Certificate Authorities like us. Management wants the intermediate certificates signed and disclosed to CCADB before Chrome’s rules change on June 15. If we wait for the new facilities to be ready, we could miss that window."

"How are we going to do that when the HSMs aren't going to be available in time, as we also have to obtain parent CA signatures and arrange cross-signing based on the keys generated from the new Crypto4A HSMs?" asked another equally puzzled teammate.

Below is the plan as outlined by Ajit after discussing it with other senior leaders:

- Generate keys at our existing audited facility using Utimaco HSMs.
- Obtain intermediate CA certificates while the infrastructure is being prepared.
- Disclose the certificates to CCADB, and get them cross-signed by Sectigo before the policy cutoff.
- Transfer those keys into Crypto4A HSMs at our new facilities once ready.

The plan sounded simple enough for the team. They had done private-key wrapping and unwrapping multiple times. The team planned to prepare for the migration and rehearse the transfer on their existing Utimaco HSMs during Wednesday's key ceremony, using the actual CA keys, before Parth went on vacation, after which the team was happy to take over the testing, compliance and disclosure procedures on their own. Everything was going according to the plan, but mid-week they hit a snag. They discovered that they couldn't transfer the private keys directly between the two vendor HSMs with the tools they had, so they had to write a custom Python script for the migration. Parth was slightly worried that his vacation plans were in jeopardy with this snag, but without getting discouraged he was able to pull off the Python script and migration rehearsal by the end of the week. And for the team, everything was going well. They were able to complete the testing, CCADB disclosure and cross-signing steps shortly after that. Nobody suspected anything wrong. Unknown to them, the certificates that were disclosed and cross-signed contained public keys whose private values fit in just one byte. One line of the script kept only the first byte when it read back each affected private key. That created a second, weak key alongside each strong original. The labels were so similar that the team picked the weak keys when they requested the certificates. The weak keys still produced valid public keys and signatures that verified. Nobody checked whether the public keys in the certificates matched the ones originally generated on the Utimaco HSMs. 

The gravity of the mistake can be understood when we realize that, even at a trillion calculations a second, recovering a properly generated P-384 private key from its public key would take far longer than the universe has existed. The bug left only 255 possible values, far fewer than the 10,000 combinations of a four-digit PIN. These weak keys could be recovered almost instantly.



Sam's Coffee, Toronto.

After months of not having any luck with stealing credentials at the café, Mads finally got a ping from his online friend Xavier saying he’d figured out a way to sign website certificates with the private key of an already trusted intermediate CA. Mads got confused and enquired how Xavier gained such a powerful ability. Xavier mentioned he'd used a tool that checks public CA certificates in CCADB for weak keys. He found eight intermediate CAs whose private values fit in a single byte. And now that they had the intermediate CA’s private key, they could sign certificates in its name, even for websites they didn’t control. If a visitor’s browser reached one of their fake sites and accepted the certificate, the fake site could pass for the real one. That's why Mads and Xavier made a deal to employ the attacks together to steal credentials from people at the café. 

That Tuesday afternoon, Sara made a stop at Sam's Coffee to get some work done. While at the café, she also checked www.ticketmaster.ca to confirm the showtime for the concert she was taking her dad to. She was looking forward to it because it was the band that she and her dad used to listen to in the car when she was young. Again, the café's DNS resolver gave Sara's browser the wrong server address hosted by Mads. This time, though, Sara's browser accepted the certificate. The page looked just like Ticketmaster, so she entered her login details. Since this impersonated webpage was hosted and owned by Mads, the credentials were saved in a database he owned. Sara left the page without realizing her credentials had been stolen. By the time Sara got to the venue, Mads had already sold the tickets through her account. 

A few days later, when Sam got to see Sara again at the café, he noticed that she seemed very dull. When Sam asked, Sara revealed that at the concert venue, the attendant scanned her tickets and told her they were no longer valid. "I have no idea how it is even possible that the tickets in my account were stolen!" said Sara, bewildered. Sam told her how sorry he was. He had no idea it had started right there in his café.


*Note: The eMudhra incident was real. Sara’s experience and the scenes inside eMudhra’s office are fictional. In October 2026, an independent researcher discovered that eight eMudhra intermediate certificate authorities had weak private keys and reported the problem. eMudhra reported no known misuse. The story assumes Sara’s browser didn’t enforce Certificate Transparency. Google said Chrome’s default checks would have rejected a forged website certificate in Sara’s situation because no website certificates from the affected authorities had been publicly logged before Google blocked them. For details, see [Google’s explanation](https://blog.google/security/protecting-chrome-and-android-users-from-compromised-emudhra-intermediate-ca-certificates/) and the [Mozilla Bugzilla incident report](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449).*