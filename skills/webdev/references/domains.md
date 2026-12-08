# Custom domains

The owner connects and removes custom domains in Dashboard Settings › Domains; no tool or
endpoint does it for them. `GET <config-plane>/infra/domains` is read-only and is the source for
every statement about a domain or its DNS:

| Field | Meaning |
| --- | --- |
| `domains[].status` | `active`: serving the published site. `pending` / `verified`: the platform is still checking DNS or finishing setup. `failed`: not serving; `reason` says why. `unknown`: the platform could not read the state. |
| `domains[].source` | `custom`: the owner manages DNS at their own provider. `purchased`: bought through Manus, which manages its DNS. |
| `domains[].purchaseStatus` | Purchased domains only, and it outranks `status`: `registering` is not live yet, `register_failed` did not register. |
| `dns.cnameTarget` | CNAME value for a `custom` hostname. |
| `dns.aRecords` | Both A records, for a `custom` root domain whose DNS provider does not accept a CNAME there. |

Read it before each domain or DNS answer and again after the owner reports a change. Take record
values only from `dns`; the project's published address is not a DNS target. The record name is
the part of the hostname left of the registered domain (`www` for `www.example.co.uk`), or `@`
for the registered domain itself. A hostname absent from `domains` is not connected yet: give
the records from `dns` and say it must also be added in the Domains panel before it can serve.
If the owner bought that hostname's domain through Manus, give no records: it is connected from
the purchased domains in that panel, which sets its DNS.

Never give DNS records for a `purchased` domain; its waiting, reconnecting and management happen
in the Domains panel. Never ask the owner to change DNS for an `active` hostname. Hostnames are
separate bindings: `www` can be `active` while the root domain is `failed`, and a root domain
that the registrar forwards to `www` needs no binding of its own.
