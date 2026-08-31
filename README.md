## Sam Petersen

I design, build and ship consumer software on my own — iOS and web, from the first
sketch to the App Store listing and the payment webhook.

### Shipped

**[Synapse — Learn AI & Prompting](https://apps.apple.com/us/app/synapse-learn-ai-prompting/id6760946880)** · live on the App Store
A structured course app for learning to work with language models. SwiftUI, Firebase
Auth and Firestore, StoreKit 2 subscriptions, Cloud Functions for entitlement and
receipt handling. [learnsynapse.app](https://learnsynapse.app)

**[HUE](https://huebloom.app)** · live at huebloom.app
Personal colour analysis from a single selfie. Browser-side face and lighting
detection, the classifier itself server-side in a Cloudflare Worker, Stripe checkout,
and an HMAC-signed entitlement token so the paid report cannot be unlocked by editing
a URL.

**[Firefly Garden](https://sampetersen007-byte.github.io/firefly-garden-site/)** · TestFlight
A logic puzzle game — 100 handmade levels across four worlds, plus an endless mode.

### How I work

I care more about whether a check can actually fail than about whether it is green.
A few habits that show up throughout these repos:

- **Every guard ships with a mutation harness.** If I can delete a rule and the test
  suite stays green, that rule was never tested — it was decoration. The commit hook
  in [dotclaude](https://github.com/SAMPETERSEN007-byte/dotclaude) refuses to let me
  commit until all of its mutations are killed.
- **A zero is a measurement, not an absence.** The most expensive bugs I have written
  all looked like clean results: a scan whose range was empty, a checker that shared
  the engine's own assumption, a guard whose precondition could never hold.
- **Negative results get written down.** [apidrift](https://github.com/SAMPETERSEN007-byte/apidrift)
  is an API-drift detector I stopped building, with the audit trail explaining why the
  compiler already did the job better. Knowing when to stop is worth as much as
  knowing how to start.

### Also here

Prediction-market research, a market-demand scanner, an auto-tracking turret, and the
tooling that runs the rest of it. Most of my work lives in private repositories; the
contribution graph is the honest shape of it.

