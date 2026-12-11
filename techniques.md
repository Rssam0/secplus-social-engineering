# social engineering techniques

## the psychology first

Before the techniques, the levers they pull. The exam names these and expects you to spot them in a scenario:

- **Authority** - "this is IT, we need your password to fix your account"
- **Urgency** - "within the next 10 minutes or the account is deleted"
- **Fear** - "we've detected illegal activity on your account"
- **Familiarity** - using a colleague's name, or a lookalike domain you've seen before
- **Consensus / social proof** - "everyone else in the department already did this"
- **Helpfulness** - plain old wanting to be useful. This is the one that gets technical people.

If a message makes you feel rushed or scared, that feeling is the attack.

---

## phishing

**what it looks like:** email that looks like it's from someone you trust, with a link or attachment. Bad spelling is the old cliche; the good ones are perfect.
**what they want:** credentials, a malware install, or a payment.
**how to stop it:** don't click links in email, go to the site yourself. Report it instead of deleting it quietly, so the security team knows it landed. Mail filtering and DMARC help but don't finish the job.

Variants worth knowing as separate words:

- **Spear phishing** - aimed at one person, using details about them (their project, their manager's name). Way more convincing than a mass email.
- **Whaling** - spear phishing aimed at executives, because they can approve big payments.
- **Vishing** - voice. A phone call, or a voicemail asking you to call back a number they control.
- **Smishing** - SMS. A text with a link, usually "your parcel" or "your bank".
- **Pharming** - redirecting you to a fake site even when you typed the right address (poisoned DNS or a hosts file edit). No dodgy link needed.

## pretexting

**what it looks like:** a made-up story that gives them a reason to ask for what they want. The pretext is the character they're playing - a new starter, an auditor, a supplier's accounts team.
**what they want:** information, or an action ("just reset it for me, I'm locked out").
**how to stop it:** verify identity through a channel you chose, not the one they gave you. Call the number in the directory, not the number in the email.

## baiting

**what it looks like:** leaving something tempting where you'll find it. A USB stick in the car park labelled "payroll 2026". A download that's "free" but needs an installer.
**what they want:** you to plug it in or run it, which gives them code execution.
**how to stop it:** don't plug in found media. Ever. Hand it to IT.

## tailgating (and piggybacking)

**what it looks like:** following someone through a door that needs a badge, often with their hands full, often with a friendly excuse. Piggybacking is when you know and let them in.
**what they want:** physical access inside the building.
**how to stop it:** one badge, one person. Challenge politely. Reception and turnstiles and man traps help, but the culture is the actual control.

## shoulder surfing

**what it looks like:** someone reading your screen or your keyboard over your shoulder, in an office, a cafe, a train.
**what they want:** passwords, PINs, whatever's on the screen.
**how to stop it:** privacy screens, lock the screen when you stand up, don't type sensitive stuff in a crowd.

## dumpster diving

**what it looks like:** going through your rubbish. Old drives, printouts, sticky notes with passwords, org charts, letterhead.
**what they want:** information to build a pretext or a spear phishing email.
**how to stop it:** shredding, and a policy about what never goes in a bin. Old drives get wiped or physically destroyed, not just thrown out.

## watering hole

**what it looks like:** they compromise a website your target's staff visit a lot - an industry forum, a supplier's site - and wait for people to come to them.
**what they want:** to infect a specific group without emailing them.
**how to stop it:** patching the browser, and the same "don't trust the site just because it's familiar" instinct. Hard to spot, honestly.

## impersonation

**what it looks like:** pretending to be someone specific - your CEO, the police, a vendor's support tech. Often pairs with spoofed caller ID or a lookalike email address.
**what they want:** whatever that person could ask for.
**how to stop it:** callback verification on a number you already have. Voice cloning makes "but I recognised their voice" a much weaker argument than it used to be.

## business email compromise (BEC)

**what it looks like:** a real-looking email from "the boss" or "the supplier" asking for a payment or a change of bank details. No malware, no link. Just a convincing request for money. Often no attachment at all, which is why filters miss it.
**what they want:** a transfer. Or a change of the supplier's bank details to theirs.
**how to stop it:** out-of-band verification of any payment change, every time, no exceptions for seniority. Dual approval on payments. This is one of the most expensive attacks in the real world precisely because it's so low tech.

---

## the controls that actually help

- **User training** - regularly, with realistic simulations, not once a year
- **Verification callbacks** on a known number for anything involving money or credentials
- **MFA** - the single best technical backstop, because a stolen password alone stops being enough
- **Least privilege** - if the account can't do much, the phish is worth less
- **Reporting culture** - people must be able to say "I clicked it" without being punished, or they'll hide it and you'll find out from the logs a week later
- **Policies** on payments, media, and badges, and actually enforcing them
