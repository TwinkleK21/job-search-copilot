# Public job board addresses

Many employers use a hosted board with public JSON. Find the company's short name (the "slug") in its careers page links, then put it in the address.

| Board | Address | Useful fields |
|---|---|---|
| Ashby | `https://api.ashbyhq.com/posting-api/job-board/<slug>` | `jobs[].title`, `location`, `secondaryLocations`, `publishedAt`, `jobUrl` |
| Greenhouse | `https://boards-api.greenhouse.io/v1/boards/<slug>/jobs` | `jobs[].title`, `location.name`, `first_published`, `absolute_url` |

A link such as `jobs.ashbyhq.com/<slug>/...` or `job-boards.greenhouse.io/<slug>/...` shows both the board and the slug.

## Tips

- Compare `publishedAt` or `first_published` with the last check. An "updated" date can change without the job being new.
- If a script can't reach the address, open it in a browser and read the JSON from the page.
- For companies with their own careers site, search there and sort by newest. If no dates are shown, compare with the tracker.
- Respect each site's terms and rate limits. If a site blocks you or shows a CAPTCHA, stop and tell the user.
