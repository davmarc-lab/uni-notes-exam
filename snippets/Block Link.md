<%*
const excludedDirs = ["snippets/", "Welcome"];
const files = app.vault.getMarkdownFiles().filter(file => 
    !excludedDirs.some(dir => file.path.startsWith(dir))
);

const callouts = [];

// 1. Loop through every markdown file and collect only callout headers
for (const file of files) {
    const content = await app.vault.read(file);
    const lines = content.split("\n");
    let inFrontmatter = false;

    lines.forEach((line, index) => {
        const trimmed = line.trim();

        // Skip YAML frontmatter
        if (index === 0 && trimmed === "---") {
            inFrontmatter = true;
            return;
        }
        if (inFrontmatter) {
            if (trimmed === "---") inFrontmatter = false;
            return;
        }

        // Match Obsidian callout syntax: > [!type] Optional Title
        const calloutMatch = trimmed.match(/^.*?>\s*\[!([^\]]+)\][+-]?\s*(.*)/);
        if (calloutMatch) {
            const type = calloutMatch[1].toUpperCase();
            // Clean title by removing any existing ^block-id
            const title = calloutMatch[2].replace(/\s*\^[a-zA-Z0-9-]+$/, "").trim();
            const displayLabel = title ? `${title} [${type}]` : `[${type}] (Untitled callout)`;

            callouts.push({
                file: file,
                title: title,
                displayLabel: displayLabel,
                lineIndex: index
            });
        }
    });
}

if (callouts.length === 0) {
    new Notice("No callouts found in the vault.");
    return;
}

// 2. Prompt to pick a callout
const chosen = await tp.system.suggester(
    (c) => {
        const label = `${c.displayLabel}: ${c.file.basename}`;
        return label.length > 80 ? label.substring(0, 80) + "..." : label;
    },
    callouts,
    false,
    "Search callouts across vault..."
);

if (!chosen) return;

// 3. Prompt for link display name (leaves blank to default to callout title)
const promptHint = chosen.title ? `Leave empty for "${chosen.title}"` : "No callout title (leave empty for raw link)";
const alias = await tp.system.prompt(`Link display name (${promptHint}):`, chosen.title);
if (alias === null) return;

// 4. Read the chosen file fresh, append ^block-id to the callout header if missing, and save
const targetContent = await app.vault.read(chosen.file);
const targetLines = targetContent.split("\n");
const targetLine = targetLines[chosen.lineIndex];
const existingIdMatch = targetLine.match(/\^([a-zA-Z0-9-]+)\s*$/);
let blockId;

if (existingIdMatch) {
    blockId = existingIdMatch[1];
} else {
    blockId = Math.random().toString(36).substring(2, 8);
    targetLines[chosen.lineIndex] = `${targetLine} ^${blockId}`;
    await app.vault.modify(chosen.file, targetLines.join("\n"));
}

// 5. Insert the link using custom alias, falling back to callout title
const isSameFile = chosen.file.path === tp.config.target_file.path;
const filePrefix = isSameFile ? "" : chosen.file.basename;
const finalAlias = alias.trim() || chosen.title;

const linkText = finalAlias 
    ? `[[${filePrefix}#^${blockId}|${finalAlias}]]` 
    : `[[${filePrefix}#^${blockId}]]`;

tR += linkText;
-%>
