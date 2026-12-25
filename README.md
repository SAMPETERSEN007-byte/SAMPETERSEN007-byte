## Sam Petersen

I founded [Synapse](https://learnsynapse.app), where people practice using AI and get feedback on their work.

[Firefly Garden](https://fireflygarden.app) is a logic puzzle game for iOS and Android. 100 puzzles, each with exactly one answer, and a new one every day.

[unsold](https://github.com/SAMPETERSEN007-byte/unsold) is a read-only command-line tool that finds App Store subscriptions nobody can buy. I built it with Claude after finding that four of Synapse's five were on sale in zero countries.

[Personal eVTOL design studies](https://github.com/SAMPETERSEN007-byte/evtol-design-studies) compares ten concepts for a small electric aircraft, with CAD files. Nothing has been built or flown.

### Two engineering decisions

**When to stop.** I wrote a tool to flag breaking API changes. Its best finding was a Stripe field that disappeared between SDK versions. I put the same line through the TypeScript compiler with both versions. The newer one failed on exactly that field. I shelved the tool.

**Where to check payment.** For [HUE](https://huebloom.app), customers need to reopen a paid report from an email. The server signs the access token. The [tests](https://github.com/SAMPETERSEN007-byte/hue/blob/main/worker/test-unlock-token.js) show which requests should fail.
