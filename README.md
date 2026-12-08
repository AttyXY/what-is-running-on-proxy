# what-is-running-on-proxy

Serves https://what-is-running-on.recurse.com by forwarding to one fixed upstream site. It is deployed with disco, at https://what-is-running-on.rcdis.co.

## Deploy

With the [disco CLI](https://disco.cloud/docs/) logged in to `recurse.letsdisco.dev`:

```sh
disco projects:add --name what-is-running-on --domain what-is-running-on.rcdis.co \
  --github AttyXY/what-is-running-on-proxy --deployPublicRepo
```

A push doesn't redeploy it; after one, run `disco deploy --project what-is-running-on`.

At https://www.recurse.com/domains, `what-is-running-on.recurse.com` points at `https://what-is-running-on.rcdis.co`.
