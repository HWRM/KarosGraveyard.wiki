**Homeworld Remastered Karos Graveyard** : [GitHubReconstruction](GitHubReconstruction)


In May 2020 all 1,088 pages of the original Karos Graveyard were fully reconstructed on GitHub. The process is documented below:

1. Downloaded the Karos Graveyard [Offline CHM](https://www.moddb.com/games/homeworld-2/downloads/karosgraveyardchm), with content from September 2007.
2. Opened the KarosGraveyard.CHM file with 7zip, and extracted all 1,088 HTML files.
3. Used [Pandoc](https://pandoc.org/index.html) v2.9.2.1, to convert the HTML pages to GitHub's Markdown format.
4. Ran the following command in PowerShell to test convert one page:
```powershell
pandoc FileName.html -f html-native_divs-native_spans -t gfm --wrap=none -s -o FileName.md
```
5. Ran the following command in PowerShell to convert all pages:
```powershell
gci -r -i *.html |foreach{$md=$_.directoryname+"\"+$_.basename+".md";pandoc -f html-native_divs-native_spans -t gfm --wrap=none -s $_.name -o $md}
```
6. Opened the directory containing all Markdown pages in [Visual Studio Code](https://code.visualstudio.com/). Ran a series of find and replace operations on all pages as documented below. Note, if your still using Sublime Text or Notepad++, give VS Code a shot - its fantastic!
```
_Format_
Action To Take:
    Text to Find
    Text to Replace
    Text to Find
    Text to Replace

_RegEx Replace_
Change Header:
	^Homeworld 2 : \[
	**Homeworld Remastered Karos Graveyard** : [
	\*\*\[Function Reference\]\(FunctionReference.html\)\*\* :: \[Scope Reference\]\(ScopeReference.html\) :: \[Variable Reference\]\(VariableReference.html\)\n\n
	nothing
Remove extra leading spaces:
	^  - 
	- 
Remove link picture icons: (turn RegEx off for first operation)
	http://wiki.hw2.info/images/url.png
	url.png
	!\[([^\[]+)\]\(url.png\)
	nothing
Change comments heading:
	 Comments \\\[\[Hide comments/form\]\(.+
	# Comments
	There are .+ comments on this page. .+
	# Comments
	There is .+ comment on this page. .+
	# Comments
	There are no comments on this page. \\\[\[Add comment\]\(.+
	# Comments
Change footer:
	\[Page History\]\(.+\n
	nothing
	\[Valid XHTML 1.0 Transitional\]\(.+\n\n
	nothing
	Page was generated in .+ seconds
		# Page Status
		Updated Formatting? Initial  
		Updated for HWRM? Initial  

_Normal Replace_
Fix internal links:
	.html)
	)
	/edit.html "Create this page")
	)
	/edit "Create this page")
	)
	http://wiki.hw2.info/
	nothing
Make old links usable:
	(http://
	(http://web.archive.org/*/
```
7. Ran additional find and replace operations as needed.
8. As of this writing, this conversion appears to have worked very effectively. The most notable loss seems to be the loss of HTML indent formatting. It did not appear possible to properly convert the old inconsistent HTML indents into Markdown bullet trees. Attempts produced significant inconsistencies and issues. Hence some pages may need to be manually formatted with Markdown bullet trees as needed.



# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
