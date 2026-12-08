# what-is-running-on-proxy

Serves https://what-is-running-on.recurse.com by forwarding to one fixed upstream site. It is deployed with disco.

## Deploy

1. Sign in at https://disco.recurse.com with your RC account and connect GitHub.
2. Create a project from this repo and note the address it gets.
3. At https://www.recurse.com/domains, point `what-is-running-on.recurse.com` at that address.

A push to `main` redeploys it.
