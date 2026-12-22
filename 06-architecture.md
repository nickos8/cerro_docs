# 06. Architecture

How Cerro is built, as far as we can confirm. Source tags are explained in the [README](README.md#how-to-read-the-sources).

## The picture

```mermaid
flowchart LR
    U["Browser<br/>React app"] -->|"JSON + cookies"| A["API<br/>probably Laravel"]
    U --> F["Flagsmith<br/>feature flags"]
    U --> M["OpenStreetMap, CARTO<br/>maps and addresses"]
    A -. "not seen" .-> D[("Database")]
```

| Part | Address |
|---|---|
| Web app | `proto.cerrov5.wyred.tech`, served by nginx |
| API | `api.cerrov5.wyred.tech`, served by nginx |
| Feature flags | `flagsmith.wyred.tech` |

`[API]` `[CODE: index-DsG6Y6mb.js]`

## Frontend stack

| Library | Job | If you know Laravel |
|---|---|---|
| React 19 | Builds the screens | Blade, but in the browser |
| Vite | Builds the files | Laravel's Vite plugin |
| TanStack Router | Pages and page guards | `routes/web.php` and middleware |
| TanStack Query | Loads and caches API data | |
| TanStack Table | Tables with filters | |
| Zustand | Small shared state, such as the logged-in user | Session data, but in the browser |
| React Hook Form + Zod | Forms and validation | Form Requests |
| Axios | Sends requests | The HTTP client |
| Tailwind CSS 4, Radix | Styling and basic components | |
| Recharts, react-pdf | Charts; waybill and SOA PDFs | |

`[CODE: index-DsG6Y6mb.js and other built files]`

**Good to know:** PDFs such as the waybill are made in the browser, not on the server. `[CODE: _id.hwblist-BFQro8Tn.js]`

## Backend
Unseen, but it is very likely **Laravel**. The login uses `/sanctum/csrf-cookie`, which belongs to Laravel Sanctum. It also treats error 419 as an expired security token, which is a Laravel convention. `[CODE: index-DsG6Y6mb.js]` Version and packages: **GUESS (Q36)**.

## How login works
`[CODE: index-DsG6Y6mb.js]`

1. The browser asks for `/sanctum/csrf-cookie`.
2. It sends the email and password to `POST /api/login`.
3. The server remembers you with a cookie. There is no token for you to store in code.
4. The app calls `GET /api/user`, which returns your roles, permissions and company.
5. The user is kept in the browser's storage, so a page refresh is quick.

*Example: Cx logs in. `/api/user` lists `book-client`, so the Create Booking button appears.*

## How pages are protected

| Check | What happens if it fails |
|---|---|
| Logged in? | Sent to the login page |
| Has the module's permission group? | Sent to the dashboard |
| Is the module switched on for this company? | "Module unavailable" page |
| Is maintenance mode on? | "Under maintenance" page |

`[CODE: index-DsG6Y6mb.js]`

These checks run in the browser, so they only hide things. The server must check too. The API does return 403 for some requests. `[SCREEN: 403]`

## How errors are handled
`[CODE: index-DsG6Y6mb.js]`

- **401:** "Session expired!", then back to login
- **403:** the 403 page, or the login page if the company is suspended
- **419:** gets a new security token and tries once more
- **500:** the 500 page

## How data stays fresh
Some lists reload by themselves, for example every 10 seconds for pending bookings on Shipping. `[CODE: api-Dve_CP-m.js]` We found no live connection such as WebSockets for this data.

*Example: Cx creates a booking. You don't need to refresh: lists that reload themselves will show it shortly.*

## Folders
We only have built files, so the real source folders are unknown. The page names suggest one file per page, which is how TanStack Router usually works: **GUESS (Q36)**. For example, `_id.update-…js` matches the page `…/$id/update`.

To find the code for a feature today, use [08-find-a-feature.md](08-find-a-feature.md).
