To use LaTex in Windows system!

# **Download the MikTex**
Go to this link and download the Windows version MikTex.
* https://miktex.org/download

# **Windows Terminal**
1. Open your Microsoft Store.
2. Search Windows Terminal and download it.

# **Text Editor**
Go to this link and download the Sublime Tex.
* https://www.sublimetext.com/

# **PDF viewer**
Go to this link, select the operating system that matches you and download SumatraPDF.
* https://www.sumatrapdfreader.org/download-free-pdf-viewer

# **Workflow**
1. Open your Sublime Text and load in your thesis template and start editing.
2. Open the Windows Terminal and use > `cd` .\your_thesis_template_file_location\ .
* The file path cannot contain spaces ( ) or dashes (-) .
3. Compile thesis template by > `xelatex` main.
* During the compiling, you will be asked to download the package required by the thesis template. Just install it.
4. Compile the reference by > `biber` main.
5. After finishing all editing compile twice > `xelatex` main.
* `xelatex` -> `biber` -> `xelatex` -> `xelatex`.
6. Open your SumatraPDF and check the compiled pdf file.



