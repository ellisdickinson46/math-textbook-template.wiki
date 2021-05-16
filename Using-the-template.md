# Understanding the LaTeX

It is important to understand how to use LaTeX. This section will illustrate the basic syntax required to safely modify the template for your Maths Classes.

Do note that the syntax used in the template has been heavily modified for semantics and ease of use thus it may not be applicable for use directly outside of the template, as many definitions are contained within the preamble of the document.

## Basic Syntax

All LaTeX documents generally follow the same structure no matter their end appearance. Documents are divided into: Sections, Subsections, Subsubsections and Paragraphs; these can be remapped to alternate purposes at will, as they have been in the template.

### Document Structure

| Syntax             | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| `\begin{document}` | Marks the start of the document content, usually found at the end of the preamble. |



### Content Structure

| Syntax              | Description                                                  |
| ------------------- | ------------------------------------------------------------ |
| `\subsection{}`&nbsp;&nbsp;     | This command will define a section. These are used in the template to define unit lessons/modules to divide the unit. In the curly braces, you should define the section title (without its numbering as this will be handled automatically). |
| `\subsection*{}`    | Same as `\subsection{}` however no visible title is created. |
| `\exercise{}`       | This command will define a subsubsection (same as `\subsubsection`). In the template subsubsection are used to define exercises. |
| `\exercise*{}`      | Same as `\exercise{}` however no visible title is created.   |



## Packages and Preamble

The Preamble is a section of a LaTeX document that contains macros and additional formatting information that is used when constructing the content of the document. This code is always above the document content.

:information_source: **In future revisions of the code, the preamble will be compartmentalised away from the main document to prevent accidental modification.**



### Requisite Packages:

At the moment this template depends on the following packages to function:

* xcolor
* geometry
* titlesec
* tikz
  * shapes.misc
  * calc
* setspace
* fontspec
* tcolorbox
* varwidth
* enumitem
* multicol
* fancyhdr
* booktabs
* tabularx
* mathtools
* tasks
* anyfontsize
* adjustbox
* bookmarks

## Document Metadata

For ease of modification, there is a section of the `main.tex` template file for teachers to modify the document metadata. This information includes:

* Unit Title
* Unit Number
* Course
* Subtitle (e.g. Last revised by...)





## Advanced Syntax


