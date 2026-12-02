# Hard rules

These rules exist because each one was broken at least once.

## 1. Verify live before you claim anything

"Page X doesn't exist" or "the FAQ is thin" only after a live check. Memory and notes tell you where to look, not what is there now. Sitemaps are often incomplete: combine the sitemap with your CMS page list before you conclude that a page is missing.

## 2. Test AI-facing assets with an AI-crawler user agent

Some CDNs and bot rules treat AI crawlers differently from browsers. A file like `llms.txt` can return 301 to a browser and 404 to GPTBot or ClaudeBot. Test with those user agents (and a plain fetch tool), not with your browser.

## 3. Roll out to every language

A content change on your main language goes to all other languages too. Rewrite natively, never translate literally. Look up the page ID per language and verify each one separately. Slugs rarely map 1:1.

## 4. Facts come from one source of truth

Prices, plans and what is included live in one master page or table. Everything else links to it or copies from it. Integrations and add-ons are never "included" unless the master says so.

## 5. Visible FAQ and FAQ schema are word-for-word identical

Generate the schema from the same Q&A array that renders the page. Before adding schema, scan the head, footer and body for existing blocks so a second one never appears.

## 6. Publish only after explicit approval

- Approval is per language or per bundle, and you say which.
- Take a backup of the payload before every update.
- After publishing, **read the state back**. A 204 proves nothing.

## 7. Cross-reference signals

A topic that shows up in two or more sources (search data, sales calls, support tickets, competitor sitemap changes) gets priority. Name the sources.

## 8. No generic advice

Every insight carries a URL, a metric, an action and a success measure. If it can't, it isn't an insight yet.

## 9. Block order on drag-and-drop pages

Definition right after the hero, comparison table after the main content, FAQ last.

## 10. Keep marketing flows free of sales tasks

Follow-up in marketing automation goes through email or LinkedIn. No call tasks for the sales team.

## Quality gate for FAQ additions from tickets or calls

Add an item only if it is (a) a broadly recognisable question someone would also ask an AI assistant, not only support, and (b) well enough supported to publish as fact. Don't publish raw error codes or one-off complaints with no clear cause.
