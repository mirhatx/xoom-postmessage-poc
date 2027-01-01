# Xoom help/blog postMessage → DOM XSS PoC

Security-test page for an authorized bug-bounty report. It runs script on `help.xoom.com`
after one click, via the empty entry in that site's postMessage origin allowlist.

Use `https://<this-page>.` with a final dot (that trailing dot is the bypass). Type made-up
values only; nothing is stored or sent anywhere.
