# Quickstart: Building the Book with Docusaurus

**Purpose**: This guide provides the basic steps to set up a local Docusaurus environment, allowing you to build and preview the book.

## Prerequisites

- [Node.js](https://nodejs.org/en/) (v18.0 or later)
- [Yarn](https://yarnpkg.com/) (or npm, which comes with Node.js)

## 1. Initial Docusaurus Setup

This step only needs to be done once for the entire project. If the `docusaurus` directory already exists, you can skip to step 2.

1.  **Navigate to the project root.**
2.  **Create a new Docusaurus site:**
    ```bash
    npx create-docusaurus@latest docusaurus classic
    ```
3.  **Navigate into the new directory:**
    ```bash
    cd docusaurus
    ```
4.  **Install dependencies:**
    ```bash
    yarn install
    ```

## 2. Adding Content

The book's content, written in Markdown, resides in the `docs/` directory at the root of this repository. The Docusaurus setup from step 1 will need to be configured to find these files.

1.  **Symbolic Link (Recommended):** To keep the book content in the root `docs/` folder while the Docusaurus site uses it, you can create a symbolic link. From inside the `docusaurus` directory:

    *   **Windows (in Admin PowerShell):**
        ```powershell
        New-Item -ItemType Junction -Path .\docs -Value ..\docs
        ```
    *   **macOS/Linux:**
        ```bash
        ln -s ../docs ./docs
        ```

2.  **Copying (Alternative):** Alternatively, you can copy the entire `docs/` directory from the repository root into the `docusaurus/` directory. You will need to re-copy it every time there are changes.

## 3. Running the Local Development Server

1.  **Navigate into the `docusaurus` directory.**
2.  **Start the server:**
    ```bash
    yarn start
    ```
3.  **Open your browser** to [http://localhost:3000](http://localhost:3000). The site will automatically reload as you make changes to the Markdown files in the root `docs/` directory.

## 4. Building the Static Site

To create a production-ready build of the website:

1.  **Navigate into the `docusaurus` directory.**
2.  **Run the build command:**
    ```bash
    yarn build
    ```
3.  The static files will be generated in the `docusaurus/build` directory, which can then be deployed to GitHub Pages.
