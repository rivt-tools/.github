rivt-tools
rivt-tools
Repository navigation
Code
Issues
Pull requests
Agents
Actions
Projects
Wiki
Security and quality
Insights
Settings
Files
Go to file
t
T
.gitignore
LICENSE
README.md
logo.png
tool-launcher-new.pyw
tool_launcher.py
url.txt
rivt-tools
/
README.md
in
main

Edit

Preview
Indent mode

Spaces
Indent size

4
Line wrap mode

Soft wrap
Editing README.md file contents
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
# rivt Tools

A launcher for engineering tools that each live in their own folder (usually their
own git repo). Double-click `tool-launcher-new.pyw` (or run `python tool_launcher.py`)
to open it.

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
