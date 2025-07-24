# 🔧 Step 1: Install Required Tools

## 1. Install MiKTeX
Download and install the Windows version of [MiKTeX](https://miktex.org/) from the official website.

## 2. Install Windows Terminal
1. Open the Microsoft Store.
2. Search for [Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701?ocid=webpdpshare) and install it.

## 3. Install Sublime Text (Editor)
Download [Sublime Text](https://www.sublimetext.com/) for Windows.

## 4. Install SumatraPDF (Viewer)
Download [SumatraPDF](https://www.sumatrapdfreader.org/free-pdf-reader) for Windows.

> ✅ Key Feature: **SumatraPDF** automatically refreshes the PDF view whenever the file is recompiled by LaTeX, no need to close and reopen the file manually.

***

# 🚀 Step 2: Compile Your Thesis

## 1. Open Your Project in Sublime Text
Load your thesis template folder and start editing your `.tex` files.

## 2. Navigate to Project Directory in Windows Terminal
Open Windows Terminal and navigate to your project directory:
```sh
cd .\your_thesis_template_file_location\
```

> ⚠️ Avoid using spaces in folder names.

## 3. Compile the Main Document
Run:
```
xelatex main.tex
```

> MiKTeX may prompt you to install missing packages. Accept and install them.

## 4. Compile Bibliography
Run:
```sh
biber main
```

## 5. Final Compilation
To resolve references, compile again:
```sh
xelatex main.tex
xelatex main.tex
```

> The full compile sequence:
> `xelatex` → `biber` → `xelatex` → `xelatex`

## 6. View the Output
Open the generated `main.pdf` file using **SumatraPDF** to check the result.