

# Amazon Listing Research

Build a decision-ready Excel workbook that turns Amazon competitor research and verified product data into SKU-specific Listing content. This Skill is not limited to any Amazon category.

## Route the request

1. **ASIN discovery.** If the user gives search criteria, find the requested number of qualifying ASINs. If no criteria are supplied, ask for the Amazon marketplace, target product category, competitor count, desired competitor range or positioning, and any inclusion/exclusion requirements before searching. Do not assume a category, price range, or product attributes. Amazon does not disclose actual sales; use current Best Sellers Rank, category placement, review volume/rating, availability, and price as sales proxies, and state that limitation.
2. **User-supplied ASINs.** Validate them only against criteria the user states. If no filters are given, research the ASINs as supplied.
3. **Competitor research.** Capture brand, ASIN, Amazon URL, current title, visible highlights/differentiators, price, category, and the current `About this item` sequence. Preserve source order and create a faithful Chinese synthesis and selling-point label. Do not invent claims from snippets.
4. **Input collection.** When SKU details or keyword data are absent, provide separately fillable Excel templates: `SKU清单模板.xlsx` and `关键词词库模板.xlsx`. Keep both templates deliberately minimal; request only data that is needed to produce the selected Listing fields.
5. **Listing generation.** Generate the final workbook only after competitor research, SKU data, verified product facts, and keyword data are available. The writing structure must follow the actual researched segment; do not force unverified claims, certifications, warranty language, or attributes into the copy.

## Collect only missing product facts

Collect verified product facts that are relevant to the requested Listing fields: product identity, materials or technologies, certifications, warranty or after-sales facts, delivery/setup facts, prohibited claims, a SKU list, and a keyword library. Ask for the brand only when it will appear in the title, Item Highlights, bullets, or other generated content. Ask for a SKU's customer-facing size/specification only when it will appear in the title, bullets, or variant copy. Do not require either field merely because a `SKU清单` sheet exists.

### Input-template rules

- `SKU清单模板.xlsx` must include only the fields needed to identify and differentiate SKUs, plus optional columns for `品牌` and `产品尺寸/规格`. Label these two columns as `仅在需要写入标题/五点时填写`; leave them blank otherwise.
- `关键词词库模板.xlsx` should show exactly **one** green-filled example row to demonstrate the high-priority keyword convention. Explain in a nearby note that green fill marks only the keywords selected as priority for natural embedding; it does **not** mean every keyword should be green. Keep all other template rows unfilled.
- In the completed `关键词词库` sheet, use green fill only for the specific keywords chosen as high priority after relevance and accuracy review, not as a blanket style for the whole library.

Use quantified performance claims, tests, certifications, warranty terms, or trials only when the user confirms them.

## Produce the workbook

Use the `Spreadsheets` skill. Preserve Sheet names and formatting if the user gives an existing workbook. Otherwise create these sheets in order:

1. `SKU清单`
2. `竞品标题`
3. `竞品五点`
4. `关键词词库`
5. `标题&五点-原始`
6. `标题&五点-埋词后`
7. `最终版listing内容`

Use consistent Arial styling, restrained blue section headers, wrapped text, readable widths, frozen headers and filters where useful. Preserve green high-priority keyword marking. Do not leave placeholders or formula errors.

### Competitor analysis

- In `竞品标题`, include title, highlights, character count, URL, source note, `标题结构顺序`, and `Highlight结构顺序`.
- In `竞品五点`, show bullets in source order with a Chinese synthesis and selling-point label. On the right, calculate five-position analysis from the present bullets—never copy old project statistics. Count multiple selling points in one bullet separately and state that rule.
- Base the recommended five-bullet sequence on calculated patterns and differentiated product facts. Do not average competitors' phrases.

### Listing writing

- Keep the title about product identity and follow the relevant competitors' title structure. Do not include technical features unless they are normally title-level identifiers in the researched segment.
- Use concise, verified Item Highlights as the second information layer.
- Make `标题&五点-原始` a bilingual master for the first SKU only, with English, Chinese, competitor/product rationale, and character counts. Its right side must explain each final bullet: logic, leading references, adopted approach, and reason.
- Use short bullet headers and normal sentence capitalization after the colon. Preserve official product and certification names.
- Make `标题&五点-埋词后` and `最终版listing内容` SKU-specific. Put brand or variant-specific specifications only when the user has supplied them for use in that field and they support the selling proposition without interrupting reading flow.
- Apply relevant high-priority keywords in source-rank order. Skip irrelevant, unsuitable, misspelled, or inaccurate keywords; do not force every keyword into visible copy.
- Generate a distinct backend Search Term for every SKU. Avoid competitor brands, punctuation, redundant visible-copy terms where practical, promotional claims, unsupported attributes, and irrelevant accessories. Measure byte length against Amazon's current backend limit.
- Keep titles at or below 75 characters unless the user provides a different current limit. Keep every bullet under 500 characters and measure actual counts.

## Validate before delivery

Verify ASIN and SKU counts, source URLs, product-fact traceability, current-bullet-derived statistics, no placeholder/formula errors, text wrapping, matching embedded/final Listing copy, and all title/bullet/Search Term limits. Save the final workbook and requested templates separately, and disclose research limitations and disqualified ASINs.
