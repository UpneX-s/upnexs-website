# Claude Design brief — UpneX Voice Agent landing page

Build a landing page for **UpneX Voice Agent** — an AI phone receptionist for property
management companies.

**Audience:** the owner or operations director of a small-to-mid property management firm,
50–500 units. Practical, sceptical, has been pitched AI before. They are not technical and
they do not want to be sold to. They respond to arithmetic, not adjectives.

**The one idea the page is built on — lead with this:**
A week has 168 hours. A property management office covering 9–4 on weekdays answers the phone
for **35 of them — 21%**. Four out of every five hours, nobody picks up. Emergencies land on
someone's personal mobile; leasing enquiries simply evaporate. That is not a pitch, it is
arithmetic, and it is true of nearly every firm this is sold to.

Show that gap visually and make it the centrepiece — two 168-cell grids (7 days × 24 hours)
side by side, "today" mostly dark against "with the agent" fully lit, is one way, but find
your own if something lands harder.

## Sections

1. **Hero** — the 21% fact. Beneath it, a missed-call log that makes it concrete:
   18:42 dishwasher flooding the kitchen · 20:15 "is the Sterling townhouse still available?" ·
   23:07 no heat, outside 28°F · 02:31 water coming through the ceiling · 06:50 rent question.
   All unanswered. Close it: *five calls, one emergency, your team finds out at nine in the morning.*
2. **The gap** — the coverage visual. 35 of 168 hours.
3. **What happens on a call** — it answers as your company and says plainly it is a virtual
   assistant; works out what the caller needs one question at a time, no menu; takes address,
   unit, name, callback number, the problem in their words, plus entry permission and pets for
   repairs; triages (burst pipe vs dripping tap, no heat in January vs a warm bedroom in May);
   tells them what happens next. The distinction that matters: an answering service takes a
   message, this finishes the job.
4. **Routing** — emergency goes to a live transfer with the on-call alerted; routine maintenance
   raises a work order; a listing enquiry goes to leasing with preferred times; rent and accounts
   to accounting; a prospective owner to new business; vendors to the maintenance coordinator.
   Configured to their extensions and inboxes, not a generic script. Fire, gas or anyone in
   danger: hang up and dial 911 first, overriding everything.
5. **It knows your portfolio** — reads live listings from AppFolio, so it quotes real addresses,
   real rents, real availability dates. Anything not publicly listed: it will not guess or invent
   a price, it takes details and says leasing will confirm. It can only repeat a number already public.
6. **Guardrails** — the trust section, and the real differentiator. It will never: quote a rent or
   deposit not on the listing; promise a repair time or vendor arrival; interpret a lease or give
   legal advice; approve a payment plan or waive a late fee; discuss a resident's account with
   anyone else; say an applicant is approved or declined; discuss schools, crime or who lives
   nearby. Every refusal is logged. Frame it around fair-housing exposure — a voice agent in this
   industry can create it in a single sentence, and this one is built to refuse.
7. **Pricing** — **$150 setup**, then **55¢ per talking minute**, billed monthly on actual talk
   time, one all-in rate. The hook: *you pay while it is talking, not while it is waiting* —
   hang-ups, wrong numbers, silent calls and cold sales calls cost nothing, and on a line taking
   30–50 calls a day a real share of them are not worth paying for. A typical evenings-and-weekends
   start runs $150–$250 a month. Widening to every call rises with use, with a monthly ceiling
   agreed first.
8. **Getting started** — nothing is ported, they keep their number, their existing menu stays as
   the fallback and we can switch back in minutes; two weeks on evenings and weekends first;
   read the transcripts together; then they decide about daytime.
9. **Close** — hear it before deciding anything. We set it up on their properties and routing,
   give them a number, they spend a week trying to catch it out. Contact hari@upnexs.com.

Include a short line that it runs on Retell, with ElevenLabs for voice and OpenAI for the
language model, and that they get a formal subprocessor notice naming each provider and what it
sees. Keep it — buyers' counsel asks, and it reads as confidence.

## Tone and craft

Plain, confident, specific. Short sentences. No exclamation marks, no "revolutionise", no
"powered by AI" as a selling point — the buyer assumes that and does not care. Every claim
should be checkable. Let the numbers carry the weight.

Make it feel cinematic and considered rather than like a SaaS template. The subject is the
after-hours call nobody answers, so there is real atmosphere available in it — night, the signal
lamp that either lights or does not, the 2am emergency. Avoid the default AI-startup look:
no purple-to-blue gradient hero, no generic three-column feature grid with icons, no stock
photography of people in offices. Typography should do the work.

Responsive, accessible, legible on a phone.

## Deliverable

A single self-contained HTML page — fonts from Google Fonts, everything else inline, no build
step. Hand the file back and it gets wired into the repo and deployed.
