# Destroy All

"Destroy All" is a hypertext science fiction poem, written in Twee for [Twine](https://twinery.org/) using the
SugarCube 2 story format. Edit the text and passages in `src/`; the playable
HTML in `build/` is a generated output.

## VS Code setup

Open the repository folder in VS Code, then install these extensions:

- **Twee 3 Language Tools** (`cyrusfirheir.twee3-language-tools`) - syntax
  highlighting, passage navigation, diagnostics, and SugarCube support.
- **Live Preview** (`ms-vscode.live-server`) - serve the built HTML and refresh
  it when files change.
- **Markdown All in One** (`yzhang.markdown-all-in-one`) - editing this
  README and other project documentation.

The repository settings enable Twee 3 Language Tools for the `sugarcube-2`
story format.

## Editing passages

- Put passage definitions in `src/*.twee`.
- The story title, author, metadata, and starting passage are in
  `src/StoryData.twee`.
- Add or edit story prose in files such as `src/start.twee`.
- Name passages with `:: Passage Name`.
- Link to another passage with `[[Passage Name]]`.
- Put shared CSS in `src/styles.css`.

After changing a `.twee` or `.css` file, rebuild the project with your usual
Twine or Twee toolchain. The repository currently includes SugarCube
2.37.3 in `.storyformats/` and an example output at
`build/Destroy-All.html`.

With `tweego` installed, rebuild and preview with:

```sh
tweego -o build/Destroy-All.html src
```

Then open `build/Destroy-All.html` directly in a browser or serve it with
Live Preview. Refresh after rebuilding.
