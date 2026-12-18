# Exception Ledger

A reviewer's desk for third-party reassessments.

Most TPRM platforms are sold on "review by exception". That only holds up if three things are true: every fact in a submission can be traced to a document, the things that must not be automated are held even when the paperwork looks fine, and the exceptions the engine creates are measured well enough to tune the rules that create them. Exception Ledger is a working build of that loop.

Live: https://shivangipriya.github.io/exception-ledger/

## What it does

You give it three things you already have:

1. the record you approved last time,
2. the submission in front of you,
3. the documents attached to it (pasted as text under `### document-name` headers).

It then:

- **diffs the two records field by field**, with date and legal-entity normalisation, so `31/03/2027` and `2027-03-31` are the same date and `Pvt Ltd` and `Private Limited` are the same entity, while `Pvt Ltd` and `Limited` are not;
- **looks for every submitted value inside the documents**, and returns the document, line and the verbatim span it found;
- **turns anything it cannot support into a reason code** instead of an approval: a changed value with no span is a request, a submission that contradicts an attached document is a hold;
- **holds the fields that paperwork cannot close**: bank account and bank name changes always need a call-back, and a bank change is only evidenced by a bank-issued document, never by the vendor's own email;
- **checks freshness**: certificates that expire inside the review horizon, screening older than the policy window, required fields missing for the tier, duplicate registration or tax IDs across the queue, and scope drift into a new risk domain;
- **writes the vendor request** from the reason codes, including the line that banking changes are not actioned from an email;
- **records the reviewer's decision and their override reason**, then reports override rate per rule, so a rule that keeps crying wolf shows up and gets tuned;
- **gates model output**: the extraction prompt is in the app, and any pasted model output is accepted only when each value carries a quote that appears verbatim in the documents.

Auto-clear is the only decision that needs no human, and it is only reached when there are no holds and no missing evidence.

## Using it

Open the app. Start a packet, or load the four synthetic packets to see each decision path: a clean auto-clear, an evidence request, a bank-change hold, and a packet where the name, the ownership, the certification date and the scope all moved at once.

Everything runs in the browser. There is no account, no server and no model call: state lives in `localStorage`, and the extraction gate validates whatever a model returned rather than calling one.

## Tested

86 engine checks run in the app under **Checks**, and in node with `node run-tests.js`. They cover record parsing, date formats, legal-entity comparison, evidence matching, contradiction detection, every rule, decision precedence, the vendor draft, the audit record, the metrics and the model-output gate.

## Limits, honestly

- Extraction from pasted text is label based (`Legal name: ...`). It does not OCR a PDF or read a scanned certificate.
- Labels are matched against an English synonym list, so a document written in another language needs its labels added to that list.
- Date parsing covers the common written forms; anything else is reported as unreadable rather than guessed.
- Rules are a starting policy, not a regulatory opinion. Thresholds, required fields and the call-back control are editable under **Rules**.
- No persistence across devices, by design: nothing leaves the browser.

## Running locally

Open `index.html` in a browser, or `python3 -m http.server` in this folder. `node run-tests.js` runs the engine suite.

---

Maintained by [Shivangi Priya](https://www.linkedin.com/in/shivangii-priyaa).
