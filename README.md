# Free email domains

A hand-checked list of 258 email domains that belong to free webmail services and internet providers, not to companies. It covers 31 regions: Gmail, Outlook, Yahoo, iCloud and Proton, plus regional services such as GMX, Mail.ru, Naver, QQ and Seznam, and the mailboxes that come with home internet from providers like Comcast, BT, Orange or Telstra.

Use it to tell a personal address from a work one: on a sign-up form, when you score leads, or before you run a B2B email list through anything that expects company addresses.

Each domain is listed only when we know who runs it and could confirm that the public, or the provider's customers, get mailboxes on it. That's why it's shorter than lists that collect every domain they've seen. If you need disposable or temporary inbox domains, use a separate list: they aren't here.

The same list, grouped by provider, is at [resolvary.com/free-email-domains](https://resolvary.com/free-email-domains/).

## Files

| File | What's in it |
| --- | --- |
| `free-email-domains.csv` | One row per domain: `domain,provider,region,kind` |
| `free-email-domains.json` | The same rows under `domains`, plus `updated` and `count` |
| `domains.txt` | Just the domains, one per line |

`kind` is `webmail` when anyone can sign up (Fastmail is the one paid service in that group) or `isp` when the mailbox comes with a home internet or mobile plan. Some `isp` domains are legacy ones a provider no longer hands out, but existing addresses still work, so they still show up in lists.

## Use it

Check the part after the `@` against the list. Lowercase it first.

```js
import { readFileSync } from 'node:fs';

const free = new Set(readFileSync('domains.txt', 'utf8').split('\n').filter(Boolean));
const isFreeEmail = (email) => free.has(email.split('@').pop().trim().toLowerCase());

isFreeEmail('jane@gmail.com');   // true
isFreeEmail('jane@acme.com');    // false
```

```python
free = set(open("domains.txt").read().split())

def is_free_email(email: str) -> bool:
    return email.rsplit("@", 1)[-1].strip().lower() in free
```

Subdomains aren't matched on purpose. A few providers give out addresses on subdomains, such as `nc.rr.com`, so if that matters to you, also check the parent domain.

## Contributing

Open a pull request or an issue with the domain, the provider that runs it and a link that shows people get mailboxes on it (the provider's own help page is best). Domains that are for sale, parked or shut down won't be added.

## License

MIT. Maintained by [Resolvary](https://resolvary.com/), which finds and checks work email addresses. Last updated December 2, 2026.
