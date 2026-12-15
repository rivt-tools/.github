# rivt-tools

**rivt-tools** are a set of independent calculation tools, with a launcher, that self organize into categories using folder names. Each tool is contained in its own folder and can be uploaded to a GitHub repo using the included bat file and the GitHub cli (for Windows). Double-click `tool-launcher-new.pyw` on windows or run `python tool_launcher.py` on any platform to open the tool browser.  Download the `rvtools-launch` repo and expand in a folder. In the same folder download the repo of a tool as a zip and expand.  The launcher will organize categories by the prefix of the tool before 

## How tools are organized

Each tool is a folder next to the launcher, named `<prefix>-<name>`:

```
rivt-tools/
    tool-launcher-new.pyw     the launcher (tool_launcher.py is the same file)
    logo.png                  logo shown in the launcher (click opens url.txt)
    url.txt                   web address for the logo link
    struct-colrebar/          category "struct", tool "colrebar"
    struct-devlen/
    geotech-retload/
    dwg-welddxf/
    ...
```

- **Category** = the text before the first hyphen, exactly as written (`struct`, `geotech`, `dwg`).
  Capitals count: `Struct-` and `struct-` are different categories.
- **Button label** = the text after the hyphen, exactly as written (`colrebar`).
- Folders without a hyphen are ignored.

## Adding, removing and renaming tools

- **Add**: copy or `git clone` the tool's folder next to the launcher with a `<prefix>-<name>`
  name, then press F5 (or go back to the category screen). A new prefix makes a new category.
- **Remove**: move or delete the folder.
- **Rename / recategorize**: rename the folder.

## rivt-tool.json

Each tool folder can carry a `rivt-tool.json` (commit it with the repo):

```json
{
  "description": "One or two sentences shown next to the button.",
  "script": "main_script.py",
  "kind": "python"
}
```

| Key | Meaning |
|---|---|
| `description` | Text shown next to the button |
| `script` | The file the button starts, relative to the tool folder |
| `kind` | `python` (run it), `open` (open with the default program) or `folder` (open the tool's folder) |
| `args` | Optional command-line arguments; `{file}` asks for a file when the tool starts |
| `python` | Optional path to a specific `python.exe` for this tool |

Without the file, the description comes from the main script's docstring, and the main
script is found automatically when the folder has only one runnable script. If there is
more than one, the launcher asks the first time and saves the choice. **Edit...** on a tool
(right-click, or its `...` button) writes the file for you.

## Using the launcher

- Click a category, then a tool's button to start it. Each tool runs in its own process.
- If a tool stops within a few seconds of starting (for example a missing package), its
  error is shown in a message box.
- **Filter** on the category screen searches the tools in every category.
- **Esc** or the mouse **Back** button returns to the categories; mouse **Forward**
Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
No file chosen
Attach files by dragging & dropping, selecting or pasting them.
