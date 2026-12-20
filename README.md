## Sam Petersen

I founded [Synapse](https://learnsynapse.app), where people practice using AI and get feedback on their work.

### Two engineering decisions

**When to stop.** I wrote a tool to flag breaking API changes. Its best finding was a Stripe field that disappeared between SDK versions. I put the same line through the TypeScript compiler with both versions. The newer one failed on exactly that field. I shelved the tool.

**Where to check payment.** For [HUE](https://huebloom.app), customers need to reopen a paid report from an email. The server signs the access token. The [tests](https://github.com/SAMPETERSEN007-byte/hue/blob/main/worker/test-unlock-token.js) show which requests should fail.
