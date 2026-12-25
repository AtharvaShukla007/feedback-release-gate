# Decisions

## 1. Labels per feedback item

**Options:** one label, several equal labels, or one main label plus optional extras.

**Chose:** one main label plus optional extras.

**Why:** the main label keeps a clear top issue for counting, and the extras stop the rest of the complaint from being lost.

**Downside I'm accepting:** it is harder to label and score than a single label, and it needs a consistent rule for picking the main one.

## 2. Choosing the main label

**Rule:** when one problem causes another, the main label is the cause.

**Why:** the root cause is what needs fixing.

**If the cause isn't stated:** label what the user actually describes. Do not guess a cause.

**Example:** "App crashes every time I try to pay, and support never replied."

- Main: crash
- Extras: payment, support

**Still open:** which label is main when a complaint has two unrelated problems.


## 3. Which app to study

**Options:** Bitwarden, or another app with public complaints.

**Chose:** Bitwarden, a password manager.

**Why:** it has public GitHub issues and App Store reviews, and clear areas to label such as autofill, sync and login.

**Downside I'm accepting:** results for one password manager may not carry over to other kinds of apps.

## 4. Where the feedback comes from

**Chose:** App Store reviews as the main source, GitHub issues second.

**Why:** reviews are closer to everyday customer feedback. GitHub issues add long, technical bug reports, so I can check whether the labeller does worse on one style than the other.

**Rules:** save the source and platform with every item. Do not commit raw reviews or usernames to this public repo.

**Still to check:** the terms for using Apple's review feed.
