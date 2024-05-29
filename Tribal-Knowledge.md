# NIP-05 Identities
To configure NIP-05 identifiers on a FanFares deployment similar to our <_person_>`@team.fanfares.io`, just follow this outline:
- Set up a NIP-05 server (such as LNbits with its NIP-05 extension, served by Caddy) on a registered domain name.
- Add a new configuration block on the server to handle the FanFares requests. For Caddy, start with:
```
team.fanfares.io {
  respond "FanFares is awesome!"
}
```
- Add a CNAME record to the DNS configuration for your domain (e.g. `fanfares.io`), pointing the new subdomain (e.g. `team`) to the NIP-05 server domain.
- Check your new `https://team.fanfares.io` in a browser to ensure you see the test message. This will also trigger Caddy's creation of SSL certs.
- Add the new `team.fanfares.io` domain in the LNbits NIP-05 extension, and add the individual NIP-05 identifiers.
- Replace the test message with the reverse-proxy configuration, similar to (if using LNbits NIP-05 extension, pay attention to the <_domain-key_>):
```
team.fanfares.io {
  handle /.well-known/nostr.json* {
    rewrite /.well-known/nostr.json* /nostrnip5/api/v1/domain/<domain-key>/nostr.json
    reverse_proxy 127.0.0.1:5000
  }
}
```
- Access your equivalent of `https://team.fanfares.io/.well-known/nostr.json?name=abcname` to verify it works.
- Congrats... your new NIP-05 identifiers are ready to be used in all your favorite apps!
