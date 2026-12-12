<%*
const files = app.vault.getMarkdownFiles();
const items = [];

for (const file of files) {
    const cache = app.metadataCache.getFileCache(file);
    if (cache?.headings) {
        for (const h of cache.headings) {
            items.push({
                heading: h.heading,
                file: file.basename,
                level: h.level,
                display: `${"#".repeat(h.level)} ${h.heading}  >  ${file.basename}`,
            });
        }
    }
}

const sorted = items.sort((a, b) => 
    a.level - b.level
);

const chosen = await tp.system.suggester(
    (item) => item.display,
    items,
    false,
    "Search all headings in vault..."
);

if (chosen) {
    const alias = await tp.system.prompt("Link Display Name", chosen.heading);
    tR += `[[${chosen.file}#${chosen.heading}|${alias}]]`;
}
-%>
