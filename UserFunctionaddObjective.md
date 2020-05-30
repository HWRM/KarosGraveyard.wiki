Homeworld 2 : [UserFunctionaddObjective](UserFunctionaddObjective.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

\--------------------------------------------------------------------------------  
\-- Adds the named objective from the "objectives" table.  
\-- Modified version of the function found in the tutorial missions.  
\-- Arguments:  
\--    \<sObj\>: the string name of an objective. Must match a string index in the "objectives" table.  
\--    \<bSecondary\>: enter 0 (or ignore completely) for primary objective, 1 for secondary objective.  
function addObjective(sObj, bSecondary)  
    if (bSecondary == 1) then  
        objectives\[sObj\].id = Objective\_Add(objectives\[sObj\].title, OT\_Secondary)  
    else  
        objectives\[sObj\].id = Objective\_Add(objectives\[sObj\].title, OT\_Primary)  
    end  
    if (objectives\[sObj\].desc) then  
        Objective\_AddDescription(objectives\[sObj\].id, objectives\[sObj\].desc)  
    end  
end

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionaddObjective?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionaddObjective/history "Click to view recent edits to this page") :: [2006-09-01 13:19:22](http://wiki.hw2.info/UserFunctionaddObjective/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionaddObjective/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0964 seconds
