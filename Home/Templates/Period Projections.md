<%*
try {
    const actualFolder = "Health/Period/Actual";

    function parseDate(value) {
        const match = String(value || "").match(
            /^(\d{2})-(\d{2})-(\d{4})$/
        );

        if (!match) return null;

        const month = Number(match[1]);
        const day = Number(match[2]);
        const year = Number(match[3]);

        const date = new Date(Date.UTC(year, month - 1, day));

        if (
            date.getUTCMonth() !== month - 1 ||
            date.getUTCDate() !== day ||
            date.getUTCFullYear() !== year
        ) return null;

        return date;
    }

    function addDays(date, days) {
        const result = new Date(date);
        result.setUTCDate(result.getUTCDate() + days);
        return result;
    }

    function addMonths(date, months) {
        const first = new Date(Date.UTC(
            date.getUTCFullYear(),
            date.getUTCMonth() + months,
            1
        ));

        const lastDay = new Date(Date.UTC(
            first.getUTCFullYear(),
            first.getUTCMonth() + 1,
            0
        )).getUTCDate();

        return new Date(Date.UTC(
            first.getUTCFullYear(),
            first.getUTCMonth(),
            Math.min(date.getUTCDate(), lastDay)
        ));
    }

    function formatDate(date) {
        const month = String(date.getUTCMonth() + 1).padStart(2, "0");
        const day = String(date.getUTCDate()).padStart(2, "0");
        return month + "-" + day + "-" + date.getUTCFullYear();
    }

    const files = tp.app.vault.getMarkdownFiles()
        .filter(file => file.path.startsWith(actualFolder + "/"));

    const records = files.map(file => {
        const fm = tp.app.metadataCache.getFileCache(file)?.frontmatter;

        return {
            start: parseDate(fm?.p_start),
            end: parseDate(fm?.p_end)
        };
    })
    .filter(record => record.start && record.end)
    .sort((a, b) => a.start - b.start);

    if (records.length < 7) {
        throw new Error("Seven completed actual periods are required.");
    }

    const recent = records.slice(-7);
    const intervals = [];

    for (let i = 1; i < recent.length; i++) {
        intervals.push(
            Math.round(
                (recent[i].start - recent[i - 1].start) / 86400000
            )
        );
    }

    const durations = records.slice(-6).map(record =>
        Math.round((record.end - record.start) / 86400000) + 1
    );

    const cycleAverage = Math.round(
        intervals.reduce((a, b) => a + b, 0) / intervals.length
    );

    const durationAverage = Math.round(
        durations.reduce((a, b) => a + b, 0) / durations.length
    );

    const today = parseDate(tp.date.now("MM-DD-YYYY"));
    const horizon = addMonths(today, 12);

    let nextStart = addDays(recent[6].start, cycleAverage);
    const predictions = [];

    while (nextStart <= horizon && predictions.length < 30) {
        predictions.push({
            start: new Date(nextStart),
            end: addDays(nextStart, durationAverage - 1)
        });

        nextStart = addDays(nextStart, cycleAverage);
    }

    tR += "# Forecast calculation test\n\n";
    tR += "Cycle average: " + cycleAverage + " days\n\n";
    tR += "Duration average: " + durationAverage + " days\n\n";
    tR += "| # | Start | End |\n|---|---|---|\n";

    predictions.forEach((prediction, index) => {
        tR += "| " + (index + 1) + " | ";
        tR += formatDate(prediction.start) + " | ";
        tR += formatDate(prediction.end) + " |\n";
    });

} catch (error) {
    tR += "ERROR: " + String(error) + "\n";
    tR += error.stack || "";
}
%>