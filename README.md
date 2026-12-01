# Scripts

A small collection of personal command-line scripts.

## Scripts

### `bash/mkmotion`

Creates a new Remotion video project with a starter composition. It initializes
a Git repository, creates a TypeScript source scaffold, and installs Remotion,
React, and TypeScript dependencies.

**Requirements:** Git and either pnpm or Node.js with npm. If a required tool is
missing, the script can offer to install it with Homebrew on macOS or apt on
other systems.

Run it from the directory where you want the new project created:

```bash
./bash/mkmotion my-video
cd my-video
```

The script prints the command to start Remotion Studio when setup is complete.

### `python/gpatch`

Builds a compact, AI-ready text snapshot of the current directory and adds an
instruction prompt. It respects Git ignore rules and an optional
`.gpatchignore` file. Binary, oversized, and files matching its high-confidence
secret patterns are omitted.

**Requirements:** Python 3 and Git. By default, the result is copied to the
clipboard when a supported clipboard utility is available; otherwise it is
printed to standard output. On Linux, clipboard support uses `xclip`, `xsel`,
or `wl-copy`.

```bash
./python/gpatch "Review this project"
./python/gpatch --stdout "Summarize these files" src/
./python/gpatch -o project-context.txt "Suggest improvements"
```

Use `--max-kb 0` to disable the default 100 KB per-file limit, or `-v` to list
the largest included files by estimated token count. Run
`./python/gpatch --help` for all options.
