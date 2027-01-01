<%*
const year = tp.date.now("YY");
const files = tp.app.vault.getMarkdownFiles();
let highest = 0
for (const file of files) {
  const fm = tp.app.metadataCache.getFileCache(file)?.frontmatter;
  const match = String(fm?.p_number ?? "").match(new RegExp(`^${year}-(\\d+)$`));
  if (match) highest = Math.max(highest, Number(match[1]));
}
const periodNumber = `${year}-${highest + 1}`;
const month = tp.date.now("MMMM");
await tp.file.rename(`P_${periodNumber} ${month}`);
-%>
---
type: ”period”
p_number: <% periodNumber %>
status: “actual”
p_start: <% tp.date.now("MM-DD-YYYY") %>
p_end: <% tp.date.now("MM-DD-YYYY", 4) %>
p_symptoms:
p_cycle_len:
notes:
---




### Projection Change Log

<!-- PROJECTION_LOG_START -->
<!-- PROJECTION_LOG_END -->
