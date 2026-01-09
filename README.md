# JSON Diff Git Template

This project is a template configured to automatically sort and format JSON files before they are committed. It uses **Husky**, **lint-staged**, **Prettier**, and **prettier-plugin-sort-json** to ensure that your JSON files are always deterministic.

## Why?

When working with JSON files in a team or across different environments, keys can sometimes get reordered. This causes unnecessary noise in git diffs, making it hard to see what actually changed. By sorting keys alphabetically and enforcing a consistent format, this template ensures that your diffs show only meaningful changes.

## Features

- **Automatic Formatting**: Runs Prettier on staged JSON files.
- **Key Sorting**: Uses `prettier-plugin-sort-json` to sort JSON keys alphabetically.
- **Git Hooks**: Pre-commit hooks set up via Husky invoke `lint-staged`.

## Getting Started

1.  **Clone the repository** (or use this template):
    ```sh
    git clone https://github.com/yalamaddisasiKumar/json-diff-git-template.git
    cd json-diff-git-template
    ```

2.  **Install dependencies**:
    ```sh
    npm install
    ```
    This command will install the required packages and set up the Husky git hooks.

3.  **Commit your changes**:
    When you make changes to a `.json` file and commit them, the pre-commit hook will automatically:
    - Sort the keys.
    - Format the file.
    - Add the changes to the commit.

## Configuration

This behavior is configured in `package.json`:

```json
"lint-staged": {
  "**/*.json": [
    "prettier --write"
  ]
}
```
