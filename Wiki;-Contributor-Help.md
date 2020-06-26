
## Editing Pages
### On the Website
First Sign up for a GitHub account. Then you can click Edit in the top right of any page.

### In GitHub Desktop
Download the [GitHub Desktop](https://desktop.github.com/) GUI application. Click File, Clone repository, select the URL tab, paste the following URL, and click Clone.  
URL: https://github.com/HWRM/KarosGraveyard.wiki.git  
All the wiki pages will be downloaded to your hard drive. You can open them up in any text editor such as [VS Code](https://code.visualstudio.com/) or Notepad++ to make changes. Once your ready to upload your changes, open GitHub Desktop. Click Fetch origin and Pull any changes from other contributors. Then click Commit to master and Push your changes to the site.
Note: [VS Code](https://code.visualstudio.com/) allows you to click internal page links to open them in the text editor. If you haven't tried it, its a big upgrade from older text editors like Notepad++.

### In Another Git Application
The wiki itself is a git repository. So you can clone it with any git application, edit the text files locally/offline, and push it back to the website.  
Git Command: $ git clone https://github.com/HWRM/KarosGraveyard.wiki.git


## GitHub Formatting
This wiki uses GitHub's Markdown syntax, which is very simple and easy to use.
- [Markdown Basics](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf)
- [Markdown Details](https://guides.github.com/features/mastering-markdown/)
- [Markdown Examples](Wiki;-Markdown-Examples)
- [Testing Sandbox](Wiki;-Sandbox)

### Markdown Guidelines
To ensure a consistent format accross the wiki, please follow these practices:
- Leave 2 blank lines before each H1/H2 heading. This makes the source easier to view in a text editor.  
- For emphasis use asterisks rather than underlines.
- For bullets use dashes rather than asterisks.
- Use lua code highlighting like so:  
\`\`\`lua  
addCamera("camera2", { -5347.623, 0, -5815.865, } , { -3735.116, 2199.638, -3459.261, })  
\`\`\`  
```lua
addCamera("camera2", { -5347.623, 0, -5815.865, } , { -3735.116, 2199.638, -3459.261, })
```

### Line Breaks
In Markdown, two spaces must be added at the end of a line to create a line break. Otherwise back to back text lines are combined into one line when rendered. Please do not use the HTML `<br>` tag on this wiki.  
Note: Its recommended to enable "render whitespace characters" in your text editor.  
```
Hello
World
```

Hello
World

```
Hello  (<-- two spaces)
World
```

Hello  
World

```
Hello

World
```

Hello

World

### Table of Contents
To automatically generate a table of contents at the top of a long page, use one of these text editor solutions:
- VS Code: https://marketplace.visualstudio.com/items?itemName=AlanWalk.markdown-toc
- Vim: https://github.com/mzlogin/vim-markdown-toc
- Sublime Text: https://packagecontrol.io/packages/MarkdownTOC
- Atom: https://atom.io/packages/markdown-toc


## Image Uploading
Upload images directly to github. This ensures images don't break when third party hosting sites go down.
1. Go to [this](https://github.com/HW-PlayersPatch/Balance_Screen/issues) page. Or visit any GitHub repository's issues page.
2. Click the **New issue** button.
3. Drag-and-drop an image onto the description field. This will start the uploading process and an image URL will appear in the editor. Alternatively copy the image itself to your clipboard (not the file), then paste the image into the description field.
4. Copy the image URL to use it in a wiki page. Format `![Alt Text](Image URL)`
5. Close the page without creating a New issue.
<img src="https://user-images.githubusercontent.com/499192/57450172-1a955f80-725e-11e9-9fed-267179bdab15.gif" alt="Example of uploading image to GitHub's CDN" width="500px">


## Deleting Pages
Currently GitHub search has a bug. When you delete a page or rename a page, a ghost of the page will still appear in search results ([Issue Post](https://github.community/t/bug-wiki-search-results-showing-deleted-pages/120001)). As a workaround:
- Prior to deleting or renaming a page, change the page contents to simply "deleted" and save/commit your changes. This way its obvious in the search results, that the page has been deleted.


## Page Content
### Pages Names
- New pages should be named like similar existing pages. The typical format is "Category;-Page-Name".
- Use dashes rather than spaces. The GitHub site will then display the dashes as spaces. For example name a page "Function;-addCamera" and it will display as "Function; addCamera" on GitHub.
- Renaming a page will break links to that page. So to rename an established page, edit the wiki locally with git. Then use a text editor to update links to the page. Run a mass find a replace like so: ](OldPageName) to ](NewPageName)
  - Note: This will create a fresh page with no prior revision history.

### Page Categories
- Page categories include: [Wiki](Wiki-Reference), [Tutorials](Tutorial-Reference), [Documentation](Documentation-Reference), [Dictionary](Dictionary-Reference), [Resources](Resource-Reference), [Tools](Tool-Reference), [Dumps](Dump-Reference), [Functions](Function-Reference), [User Functions](UserFunction-Reference), [Scopes](Scope-Reference), and [Variables](Variable-Reference).
- Most all new pages should fall under one of these categories. Documentation is basically the catch all category, so "Documentation;" should not be included in the page name.
- After creating a page in one of these categories, add a link to it on the category's reference page to ensure its easy to find.

### Function Pages
- Format new [Function](Function-Reference) pages like the [addCamera](Function;-addCamera) page.
- List all scopes that include the function at the bottom of the page.
- Add a link to the function in the [Function Reference](Function-Reference) page.
- Add a link to the function in each applicable [Scope Reference](Scope-Reference) page.

### Variable Pages
- Format new [Variable](Variable-Reference) pages using one of two styles of formatting:
  - Like the [Build](Variable;-Build) page.
  - Or like the [Effects](Variable;-Effects) page. This is similar to the source files themselves. Variable keys are listed by themsleves, followed by a description. Unindexed sub-tables are denoted using the "[" and "]" characters. Unindexed table entries are denoted using "[n]", where **n** is the position of the entry within the table.

### Placeholders
Placeholders are used when a variable or value can take many names or values. A placeholder represents a possible value. Placeholders begin with a lower-case letter indicating the type of variable. Placeholders should be surrounded by angle brackets: `<` and `>`. For example:
- **ThingToBuild = \<sUnitName\>**
- **ThingToBuild** has a value of \<sUnitName\>, where \<sUnitName\> can be "Hgn_IonTurret" or "Hgn_Intercepter".
- Variable types examples:
  - \<sString\>
  - \<iInteger\>
  - \<fFloat\>
  - \<bBoolean\>
  - \<tTable\>
  - \<oFunction\>

### General Guidelines
- Notes and tips should be preceded by "Note:" or "Tip:".
- You can add relevent discussion forum links at the end of each page in the **Related Pages** section.
- Update broken links to use archive.org like so: `[Link Text](http://web.archive.org/*/relicnews.com)`

### Deprecated Information
- Some information, links, or tools may no longer be useful or valid for Homeworld Remastered. You can ~~strike-through~~ the text like this `~~strike-through~~`, or delete/replace the information and any related links to it.

## Related Pages
- [Road Map](Wiki;-Road-Map)

## Comments

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Yes  
