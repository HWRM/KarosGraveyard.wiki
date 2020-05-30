Homeworld 2 : [UserFunctioncompleteObjective](UserFunctioncompleteObjective.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

\--------------------------------------------------------------------------------  
\-- Sets the named objective in the "objectives" table to "complete".  
\-- Modified version of the function found in the tutorial missions.  
\-- Arguments:  
\--    \<sObj\>: the string name of an objective. Must match a string index in the "objectives" table.  
function completeObjective(sObj)  
    Objective\_SetState(objectives\[sObj\].id, OS\_Complete)  
end

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctioncompleteObjective?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctioncompleteObjective/history "Click to view recent edits to this page") :: [2006-09-01 13:24:27](http://wiki.hw2.info/UserFunctioncompleteObjective/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctioncompleteObjective/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0891 seconds
