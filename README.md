# URL Smart Search

A small Next.js demo that keeps the search term in the URL (`?search=`), so a filtered
list can be shared, bookmarked and survives a reload. The example filters a list of
vehicles by brand, model or details.

- `app/page.tsx` reads the term from `searchParams` on the server.
- `components/vehicle-search-box.tsx` is the search input.
- `components/vehicle-grid.tsx` shows the results.

## Run

```sh
bun install
bun dev   # http://localhost:3000
```
