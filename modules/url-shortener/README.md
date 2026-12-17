[Learning path](../../README.md) / Service foundations

# URL Shortener

**A link expires at second 60. Someone opens it at exactly 60. Does the visit count?**

[Start with Concert Poster Links →](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fissue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[![URL Shortener in Learn mode](../../images/url-shortener.png)](https://www.buildround.in/projects?path=learn&module=url-shortener&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Mini-projects

| # | Mini-project | Question | Est. |
|---|---|---|---|
| 1 | [Concert Poster Links](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fissue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Two-way lookup | Where should a missing poster code lead? | 10 min |
| 2 | [Newsletter Link Registry](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Freuse&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Exact matches | Does changing a query string change the short code? | 10 min |
| 3 | [Campaign Alias Directory](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Falias&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Name collisions | Can two campaigns use the same alias? | 15 min |
| 4 | [Workshop Registration Deadline](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fexpiry&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Link expiry | What happens on the exact second registration closes? | 10 min |
| 5 | [Campaign Click Report](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fvisits&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Redirect counts | Should a failed redirect count as a visit? | 15 min |

## Final challenge

A link registry must reuse a live destination, protect an existing alias, and stop resolving expired entries without recycling their identities. Implement those decisions before adding resolve counts.

### Interview follow-up

How would two servers reserve the same custom alias without overwriting a live link?

**Open this module on BuildRound** · [Learn](https://www.buildround.in/projects?path=learn&module=url-shortener&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=url-shortener&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=url-shortener&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Shopping Cart](../shopping-cart/) · [All modules](../../README.md) · [In-memory KV Store](../in-memory-kv-store/)
