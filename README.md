# studio-link

1 public page that sends a session link on to LifeLabs Studio, the Mac app facilitators present from.

`https://lifelabslearning.github.io/studio-link/?ref=<session ID>` opens `lifelabs-studio://session?ref=<session ID>`, which LifeLabs Studio 0.39 or later answers by opening that session. A calendar invite or a HubSpot record can hold an https link; most will not keep a `lifelabs-studio://` one.

The page is `index.html` and nothing else: no build, no other file, no analytics, no cookie, no storage. It holds no deck content and no client name.

## Changing the page
The page's content security policy allows its 1 script and 1 style block by their SHA-256 hashes. After any change inside `<script>` or `<style>`, put the new hash in the `Content-Security-Policy` tag, or the browser refuses the block:

    python3 -c "import re,hashlib,base64,sys;t=open('index.html').read();[print(n,'sha256-'+base64.b64encode(hashlib.sha256(re.search('<%s>(.*?)</%s>'%(n,n),t,re.S).group(1).encode()).digest()).decode()) for n in ('script','style')]"

Then run the page's check, in the studio repo: `node security-tests/17-link-page.mjs` (it fails on a stale hash).
