The new FanFares architecture is leaning into nostr-based technology for added convenience and interoperability.

Below is the original graphic that I developed to describe it:

![image](https://github.com/fanfares/fanfares/assets/99223753/7573da5b-cf93-4a04-8d94-3570669f01a3)

Here are the key points:

- We will use @nostr-dev-kit/ndk as our nostr library because it provides a lot of useful features and optimizations.
- Lightning-gated podcasts are represented by NIP-99 events.
- Payment and unlocking the podcast is done via basic zap.
- Gated (encrypted) podcast is stored on Satellite.Earth CDN via Blossom.
- A FanFares DVM/bot (NIP-90) will watch for zap receipts to deliver decryption keys to the purchaser via NIP-44 direct message.

> [!note] 
> DVM is a bit of a misnomer here. A NIP-90 Data Vending Machine is supposed to be a money-in-data-out server application that responds to lightning payments and nostr events. Our FanFares DVM won't be accepting payments but it will be delivering decryption keys via NIP-44 DM to a podcast purchaser in response to zap receipts. There may be DVM-related utilities in NDK that can help with this, or [nikabrik, a DVM quickstart toolkit](https://github.com/coracle-social/nikabrik) could help us in creating it. We could just call it a "bot", but DVM is something I often say in the nostr context, just in case anyone gets confused.

