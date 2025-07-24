# 🧰 Prerequisites

You must have:
* [Zotero](https://www.zotero.org/): the leading reference manager.
* [Better BibTeX for Zotero](https://retorque.re/zotero-better-bibtex/): a plugin that enables `.bib` export with better entries.

# 📥 Step-by-Step Usage

## 1. Download a .ris file

1. Go to the article page (e.g., https://doi.org/10.1038/nature26160).
2. Download the citation in `.ris` format (often via "Export Citation" or similar).

<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/01.png" width="640">
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/02.png" width="640">

## 2. Import `.ris` into Zotero

In Zotero:
* Go to `File` → `Import`...
* Select the `.ris` file you downloaded.
* The reference will be added to your library.

<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/03.png" width="640">
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/04.png" width="640">
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/05.png" width="640">
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/06.png" width="640">

## 3. Export to `.bib` file with Better BibTeX

* Right-click the reference → `Export Item`...
* Choose `Better BibTeX` → `copy BibLaTeX to clipboard`.
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/07.png" width="640">

* Save it into your thesis project folder (e.g., `references.bib`).
* When exporting, ensure the citation key is set clearly (e.g., `Nature.556.43.2018`).

<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/08.png" width="640">
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/09.png" width="640">

### 📌 Formatting Rules:

* Use periods `.` between components (e.g., journal, volume, page, year).
* No spaces or special characters.
* End the entry like this:
    ```
    @article{Nature.556.43.2018,
        ...
    }
    ```

## 4. Cite in your LaTeX

In your `.tex` file, cite using: `\cite{Nature.556.43.2018}`

<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/10.png" width="640">

## 5. Compile your thesis

* Make sure that you include the `.bib` file in your main `.tex` (e.g., `\addbibresource{references.bib}`)
* Compile with:
    1. `xelatex`
    2. `biber` or `bibtex`
    3. `xelatex` × 2

<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/11.png" width="640">
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/12.png" width="640">
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/zotero-guide/13.png" width="640">

***

# 💡 Tips for Better Use

* Create a Zotero collection specific to your thesis.
* Regularly export and overwrite your `.bib` file when you update Zotero.
* Use consistent citekey naming to avoid duplicates or confusion.