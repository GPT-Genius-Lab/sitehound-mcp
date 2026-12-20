# Tool reference

The 7 tools on `https://sitehound.app/mcp`. All of them need a signed-in Sitehound account.

## `start_search` · Start a Sitehound search

Find the businesses of one trade in one town and check each one's website. Uses one search from the person's Sitehound plan. Takes a few minutes: it returns the search id at once; then call get_search with it. The trade and town are matched to Sitehound's lists, and the answer says which ones were used.

- Changes data; reads the public web
- Parameters:
  - `trade` (required): The kind of business, in words, e.g. "plumber", "dentist", "hair salon".
  - `place` (required): The town or city, with its state or country when it could be ambiguous, e.g. "Austin, TX".

## `get_search` · Get a search's leads

The progress of a search and its leads, best first: businesses busy on Google with a missing or broken website come first. Each lead has the reasons with what was seen (quotes from the site where there are any), how sure the check is, its Google activity, contact details and the person's own status for it. Filters and paging are optional.

- Reads only
- Parameters:
  - `search_id` (required): A search id from start_search or list_searches.
  - `problem`: Only leads with this problem. One of: no_website, gone, missing_page, server_error, not_loading, bad_certificate, not_mobile, not_secure, old, not_agent_ready.
  - `busy_only`: Only businesses reviewed on Google in the past year.
  - `sure_only`: Only leads whose problem showed for certain.
  - `status`: Only leads the person marked with this status. One of: new, called, replied, won, no.
  - `limit`: How many leads (default 25).
  - `offset`: Skip this many leads (for paging).

## `list_searches` · List past searches

The person's Sitehound searches, newest first, with their state and how many leads each found.

- Reads only
- Parameters:
  - `limit`: How many (default 10).

## `get_lead` · Get one lead

One lead from a search: contact details, every reason with what was seen, Google activity, and the person's status, follow-up date, note and history for it.

- Reads only
- Parameters:
  - `search_id` (required): A search id from start_search or list_searches.
  - `lead_id` (required): A lead_id from get_search.

## `mark_lead` · Mark a lead

Set the person's status for a lead (new, called, replied, won, no = not interested), with an optional follow-up date and note. Kept in their Sitehound account and shown on the website.

- Changes data, and can replace what was there
- Parameters:
  - `search_id` (required): A search id from start_search or list_searches.
  - `lead_id` (required): string.
  - `status` (required): string. One of: new, called, replied, won, no.
  - `follow_up`: YYYY-MM-DD. Leave out to keep the current date; an empty string clears it.
  - `note`: Replaces the lead's note. Leave out to keep the current note; an empty string clears it.

## `check_website` · Check one website

Check one business's website the way a search does: whether it loads, works on phones, is secure and up to date, and, if it works, whether its pages state prices and offer online booking (with quotes). Free, up to 20 a day per account. Takes up to a minute.

- Reads only; reads the public web
- Parameters:
  - `url` (required): The website address, e.g. example.com.

## `account_status` · Sitehound account status

How many searches the person's Sitehound account has left, and when its plan renews.

- Reads only
