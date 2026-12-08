# Evidence standard

Every post folder in this repository follows these rules.

1. **Every number traces to a primary source.** Each number in a post comes from a primary source. The folder keeps an archived copy of that source in `raw/` (raw responses, screenshots, or HTML) and records when it was retrieved, with time zone, in `sources.md`.

2. **The method and its limits are stated.** The folder's `README.md` describes how the data was collected and processed, and states what the method cannot show.

3. **The claim's scope matches the method.** A claim covers only what the method measured. For example, a test of 50 sites on one date supports a claim about those 50 sites on that date, not about all retail sites.

4. **Third-party facts are credited.** Any fact taken from another person or organization names that source and links to it.

5. **First-party tests identify their client.** Requests sent for a test identify the client that sent them, for example in the User-Agent string. Tests never impersonate real crawlers.

6. **Each folder has a review log.** `review.md` records each check done on the folder: what was checked, by which reviewer (person or model), on what date, and the result.
