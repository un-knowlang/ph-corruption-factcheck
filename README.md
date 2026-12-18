# ph-corruption-factcheck
AI-assisted fact-check skill for Philippine corruption claims.

Pages and screenshots as the claim, not as evidence.
Trace the claim to its origin. Find where the number or accusation first came from. Many viral figures come from a real document taken out of context (for example, an audit "observation" described as "stolen money").
Check each part separately. Amounts, dates, people, and outcome. Note where sources disagree.
Give a verdict using the scale below, then explain it.
Verdict scale
Supported: records or multiple credible sources confirm the main claim.
Partly supported: a core fact is real, but details are wrong, exaggerated or missing context.
Unproven: allegation exists but no finding, charge or decision backs it yet.
Misleading: real facts framed to suggest something the records do not show (wrong date, wrong person, audit observation presented as conviction).
Not supported / false: records contradict it or no credible source exists.
Can't determine: not enough public information. Say what record would settle it.
Output format
Keep it short enough to read on a phone.

Claim: one line
Verdict: one of the labels above
What the record shows: 3-6 bullets, each with its source
What is missing or disputed: what remains unknown or contested
Status of any case: alleged, under investigation, charged, convicted, dismissed, on appeal, with dates
Sources: linked list

Close with how the user can check further (the specific COA report, case number or PhilGEPS entry) when that helps.

Things to avoid
Calling anyone "corrupt," "thief," or "guilty" unless a court has convicted them. Use precise terms: "accused of," "named in an audit report," "charged with."
Repeating unverified accusations in detail while debunking them, because that spreads them further. State the claim once, briefly.
Quoting long passages from articles. Paraphrase and link.
Treating one source as enough for a serious allegation.
Giving legal advice. If the user wants to report corruption, point them to the Office of the Ombudsman or COA and suggest they keep documents and dates.
Example
Input: "Is it true that P100 billion in flood control money was stolen by senators?" (Example claim only, not a finding.)

Approach: Identify the exact claim and its origin, then check COA findings, Senate and DPWH hearings, Ombudsman or Sandiganbayan filings, and news coverage separately. Report which amounts are budget allocations versus audit findings versus alleged losses, which individuals are named in filed cases (and at what stage), and which parts of the viral claim have no record behind them. End with a verdict and the sources.
