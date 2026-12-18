# Use Atlas search from your AI agent

Atlas builds a search index of a folder of text files on your computer. Your AI agent (Claude Code, Codex,
Cursor) can then ask it "where is this discussed?" and get back a short list of files and line numbers to open,
instead of searching the whole folder itself. Atlas runs entirely on your machine.

This guide takes you from nothing to a working setup in five steps. Every command is copy and paste. The only
things you change are `/path/to/your/folder` and the example questions.

**You need:** a Mac or Linux terminal, `git`, Python 3.11 or newer (check with `python3 --version`), and a
folder of text files to search, such as code, notes, Markdown or emails saved as text.

## 1. Get the code and check it works

```bash
cd ~
git clone --depth 1 --branch mcp-setup-guide https://github.com/abhi20161997/Latent-Space-Reasoning.git
cd ~/Latent-Space-Reasoning
python3 -m venv .venv
.venv/bin/pip install numpy scipy
.venv/bin/python mcp_selftest.py
```

This puts the code in `~/Latent-Space-Reasoning`. It is the project's `research-review` branch at a commit we
tested (`a919232`), plus this guide and the self-test.

The last command is the self-test. It indexes five small sample files, searches them, starts the server your
agent will talk to, and asks it a question. You should see six `PASS` lines and then:

```
ALL 6 CHECKS PASSED. Atlas and its MCP server work on this machine.
```

If a line says `FAIL`, the text under it says why. See [If something goes wrong](#if-something-goes-wrong).

## 2. Index your folder

Replace `/path/to/your/folder` with the folder you want to search. If the path contains spaces, put it in
quotes.

```bash
cd ~/Latent-Space-Reasoning
.venv/bin/python -m atlas.cli maintain /path/to/your/folder --index ~/atlas-index --encoder hashing
```

It saves the index in `~/atlas-index` and prints a summary. Near the top, `"sources_seen"` is the number of
files it read.

Now try a search from the terminal:

```bash
cd ~/Latent-Space-Reasoning
.venv/bin/python -m atlas.cli orient "a few words about something in your folder" --index ~/atlas-index --bounded-rrf
```

Each result line names a file and the lines to read, like `[rrf] 0.709 notes/meeting.txt:L45-L48`. Atlas always
returns a list, even when nothing really matches, so check that the first few files make sense.

Good to know:

- **Start with a small folder.** 175 files took 3 seconds and 6,000 files (31 MB) took 44 seconds, but 68,000
  files (392 MB) took 79 minutes, used 13 GB of memory and produced a 2 GB index.
- On a big index the first search of a session is slow. It took 17 seconds on that 68,000-file index, and
  about a second for each search after that.
- Files that are not text, and files over 2 MB, are skipped. The summary counts them.
- PDF and Word files need an extra package (`pymupdf`). We have not tested that.

## 3. Connect your agent

Pick your agent. In each case the agent starts Atlas for you. You do not need to keep anything running.

**Claude Code**

```bash
cd /path/to/your/folder
claude mcp add atlas -e PYTHONPATH="$HOME/Latent-Space-Reasoning" -- "$HOME/Latent-Space-Reasoning/.venv/bin/python" -B -m atlas.mcp_orient --index "$HOME/atlas-index" --bounded-rrf --lean-mcp
claude mcp get atlas
```

The second command should show `Status: ✔ Connected`.

**Codex CLI**

```bash
codex mcp add atlas --env PYTHONPATH="$HOME/Latent-Space-Reasoning" -- "$HOME/Latent-Space-Reasoning/.venv/bin/python" -B -m atlas.mcp_orient --index "$HOME/atlas-index" --bounded-rrf --lean-mcp
codex mcp list
```

The second command should list `atlas` as `enabled`.

**Cursor**

This writes the file `.cursor/mcp.json` inside your folder. If your folder already has that file, add the
`atlas` entry to it by hand instead, because the command below replaces the file.

```bash
cd /path/to/your/folder
mkdir -p .cursor
cat > .cursor/mcp.json <<EOF
{
  "mcpServers": {
    "atlas": {
      "command": "$HOME/Latent-Space-Reasoning/.venv/bin/python",
      "args": ["-B", "-m", "atlas.mcp_orient", "--index", "$HOME/atlas-index", "--bounded-rrf", "--lean-mcp"],
      "env": { "PYTHONPATH": "$HOME/Latent-Space-Reasoning" }
    }
  }
}
EOF
```

Then open your folder in Cursor and go to Cursor Settings, then **Tools & MCPs**. `atlas` should be listed under
Installed MCP Servers with one tool. Switch it on if it is off.

**Any other agent** that supports MCP servers over stdio: give it the same command, arguments and `PYTHONPATH`
setting as in the Cursor file above.

## 4. Check that your agent uses it

Start your agent **inside your folder**. Atlas gives file paths relative to that folder, so an agent started
somewhere else will not find the files.

Ask it something you already know the answer to:

> Use the atlas_orient tool to find where [something in your files] is discussed. Then open the top result and
> tell me what it says.

The agent should call `atlas_orient` (it may ask your permission first), get back a list of files, and open one.
If the answer comes from the right file, it works.

Agents do not always think to use a new tool. To make it a habit, put this in the folder's instruction file
(`CLAUDE.md` for Claude Code, `AGENTS.md` for Codex, a rule for Cursor):

> A tool named atlas_orient is available. It searches a prebuilt index of exactly these documents and returns
> ranked pointers (file path plus line span) instead of text. Call it first to find the relevant files, then
> read the spans it points to, and use Grep only for anything it does not cover. The paths it returns are
> relative to the current working directory.

In our tests with Claude Code, the agent used the tool in 21 of 21 runs when this text was sent along with
the question, and in 12 of 21 runs without it.

## 5. Keep the index up to date

When your files change, run the first command from step 2 again. It only re-reads what changed, and your agent
sees the update without a restart. Adding one file to a 6,000-file folder took 3.7 seconds.

To get the newest version of this guide and the code: `cd ~/Latent-Space-Reasoning && git pull`

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| `No module named 'atlas'` | Python cannot find the Atlas code. | In a terminal, run `cd ~/Latent-Space-Reasoning` first. In an agent, redo step 3. |
| `dataclass() got an unexpected keyword argument 'slots'`, or the self-test says "Atlas needs Python 3.11 or newer" | Your Python is too old. | Install Python 3.11 or newer, delete the `.venv` folder, and redo step 1 from the `python3 -m venv .venv` line. |
| `No atlas at ...` | There is no index at that path. | Run step 2, or correct the path after `--index`. |
| `destination path 'Latent-Space-Reasoning' already exists` | Your home folder already has a folder with that name. | Rename the old folder, then run step 1 again. |
| The agent does not show `atlas`, or it is not connected. | Either Atlas or the agent setup is broken. | Run `cd ~/Latent-Space-Reasoning && .venv/bin/python mcp_selftest.py ~/atlas-index "a question"`. If that prints results, Atlas is fine: redo step 3 from inside your folder. |
| The agent tries to open a file that "does not exist". | It misread a path from Atlas. | Start the agent inside the folder you indexed, and add the instruction text from step 4. |
| `atlas_orient failed: internal error` | We saw this when a semantic index was used without its extra packages. | Run the install lines from the semantic section below. |

## Report a problem

1. Run `cd ~/Latent-Space-Reasoning && .venv/bin/python mcp_selftest.py` and copy what it prints.
2. Open a new issue at <https://github.com/dl1683/Latent-Space-Reasoning/issues/new>.
3. Say what you were doing, what you expected, and what happened instead. Paste the exact message you saw.
4. Add which agent you use and its version, then paste the self-test output.

Issues are public. The self-test output is safe to share because it uses only its own sample files. Anything
from your own folder contains your file names and words from your documents, so remove what is private first.

If this guide itself is wrong or unclear, say so on
[issue #10](https://github.com/dl1683/Latent-Space-Reasoning/issues/10).

## Optional: the semantic index

The index from step 2 matches words. The semantic index also matches meaning, which is meant to help when your
question uses different words from the document. The project's owner describes it as their current baseline,
so use it if you want to judge search quality. It costs more to set up: about 900 MB of extra packages, a
140 MB model download, and a much slower build (7 minutes 48 seconds for the 6,000-file folder that took 44
seconds above).

```bash
cd ~/Latent-Space-Reasoning
.venv/bin/pip install torch transformers safetensors huggingface_hub
.venv/bin/python -c "from huggingface_hub import snapshot_download; snapshot_download('BAAI/bge-small-en-v1.5', allow_patterns=['*.json', '*.txt', 'model.safetensors'])"
.venv/bin/python -m atlas.cli maintain /path/to/your/folder --index ~/atlas-index-semantic --encoder bge
```

Then do step 3 again with `atlas-index-semantic` in place of `atlas-index`. If you already connected the first
index, remove it first: `claude mcp remove atlas -s local` for Claude Code, `codex mcp remove atlas` for Codex.
For Cursor, running the step 3 command again replaces the file.

## Optional: is it saving you anything?

Using the tool takes tokens too. In Claude Code, having it connected added about 1,500 tokens to every request,
and each search result was about 3,700 tokens. To see whether it pays off on your work, ask the same question in
two fresh sessions, once normally and once after telling the agent not to use atlas_orient, and compare the
token or cost figures your agent reports. One question proves little, so try several, including some worded
differently from your documents.

## What was checked

Last checked on 18 December 2026 against commit `a919232`.

| Setup | What was run |
|---|---|
| macOS 26.3 on Apple Silicon, Python 3.14.2 | Every command in this guide, as written, in a fresh home folder. The self-test was also run with Python 3.12.9. |
| Claude Code 2.1.352 | Step 3, the connection check, and a real question answered through the tool. |
| Codex CLI 0.171.0 | Step 3, and a real question answered through the tool. |
| Cursor 3.0.16 | The file from step 3 matches the format the app expects, and it started the server correctly when another agent used it. **Not yet run inside Cursor.** |
| Linux, Windows | Not tested. |

The timings for the 6,000-file and 68,000-file folders, and the Claude Code figures in step 4 and in "is it
saving you anything?", were measured at an earlier commit (`31fd05c`).
