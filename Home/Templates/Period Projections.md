<%*
try {
    const folder = "Health/Period/Actual";

    const file = tp.app.vault.getMarkdownFiles().find(f =>
        f.path === folder + "/P_26-2 December.md"
    );

    if (!file) throw new Error("Test actual period not found.");

    const content = await tp.app.vault.read(file);

    const entry = [
        "### 01-01-2027 — Projection updated",
        "",
        "- **Projection:** p27-1",
        "- **Property:** `p_start`",
        "- **Previous:** 01-24-2027",
        "- **New:** 01-23-2027",
        "- **Reason:** Average cycle length changed from 25 to 24 days.",
        "- **Triggered by:** [[P_26-2 December]]",
        ""
    ].join("\n");

    const startMarker = "<!-- PROJECTION_LOG_START -->";
    const endMarker = "<!-- PROJECTION_LOG_END -->";

    const start = content.indexOf(startMarker);
    const end = content.indexOf(endMarker);

    if (start === -1 || end === -1 || end < start) {
        throw new Error("Actual period history markers are missing or misplaced.");
    }

    const result =
        content.substring(0, end) +
        "\n\n" + entry +
        content.substring(end);

    tR += "# Actual period history insertion test\n\n";
    tR += "Original note preserved; no files modified.\n\n";
    tR += "## Simulated result\n\n";
    tR += result;

} catch (error) {
    tR += "ERROR: " + String(error);
}
%>