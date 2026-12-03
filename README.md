# Blog configuration
Built with [Nikola](https://getnikola.com/); Python and dependencies are managed with [uv](https://docs.astral.sh/uv/)
(`pyproject.toml`, `uv.lock`, `.python-version`).

Setup:
* `uv sync` (creates `.venv/` with Nikola)
* `git clone https://github.com/44digits/44digits.github.io.git`
* `ln -s 44digits.github.io output`

Build and preview:
* `uv run nikola build && uv run nikola serve`

Upgrade Nikola and other dependencies:
* `uv lock --upgrade && uv sync`

Original site creation (for reference):
* `nikola init`
* `nikola subtheme -n digitheme -s spacelab -p bootstrap4`
