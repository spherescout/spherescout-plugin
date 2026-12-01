---
name: get-started
description: Set up SphereScout after install. Check the account connection and run a first free count of local businesses.
---

1. Use `get_account` to check the connection. If authentication is needed, ask the user to connect SphereScout and continue after sign-in.
2. Explain that SphereScout finds and counts local businesses by category and place, reports email and phone coverage, and can save an export of their public business contacts to the connected account.
3. Offer a free first count. Ask what kind of business and where. Use `find_category` for the category and `find_location` for the place, skipping place lookup for a whole country. Clarify ambiguous matches before running `preview_businesses` with the resolved filters. Show the count and any returned contact coverage.
4. If the user requests an export, show the preview count and quoted credit cost using the returned `confirm_with` sentence. Once the user explicitly approves, call `start_export` with the preview's `export_quote_id` and destination `connected_spherescout_account`. If the preview says exporting is unavailable, explain the reason it returns. If the quote expires or the price increases, get a fresh quote and approval before retrying. For a pending or processing export, check `get_export` with the returned `search_id` at the suggested interval. Share the download link when the export completes.
