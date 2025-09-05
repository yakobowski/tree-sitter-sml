# tree-sitter-sml

Standard ML (SML) grammar for [tree-sitter](https://tree-sitter.github.io/tree-sitter/)

## Usage

To use the `tree-sitter` command-line tool to parse SML files with this grammar, follow these steps:

1.  **Install Dependencies:**
    First, install the necessary npm packages, including the `tree-sitter-cli`:
    ```bash
    npm install
    ```

2.  **Parse a File:**
    You can now parse any SML file using the `tree-sitter` CLI. For example, if you have a file named `example.sml`, you can parse it with the following command:
    ```bash
    ./node_modules/.bin/tree-sitter parse example.sml
    ```
    This will output the syntax tree of the parsed file.
