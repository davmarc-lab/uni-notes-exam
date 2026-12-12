<%*
const excludedDirs = ["snippets/", "Welcome"];
const files = app.vault.getMarkdownFiles().filter(file => 
    !excludedDirs.some(dir => file.path.startsWith(dir))
);

// Sort alphabetically by note title
files.sort((a, b) => a.basename.localeCompare(b.basename));

const chosen = await tp.system.suggester(
    (file) => `${file.basename}  (${file.parent.path === "/" ? "Root" : file.parent.path})`,
    files,
    false,
    "Search all notes in vault..."
);

if (chosen) {
    const alias = await tp.system.prompt("Link Display Name", chosen.basename);
    
    // Only insert the link if you didn't press Esc (alias !== null)
    if (alias !== null) {
        if (alias.trim() !== "" && alias !== chosen.basename) {
            tR += `[[${chosen.basename}|${alias}]]`;
        } else {
            tR += `[[${chosen.basename}]]`;
        }
    }
}
-%>