Homeworld 2 : [UserFunctionaddSOBGroup](UserFunctionaddSOBGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**addSOBGroup(\<sSobName\>, \<sShipName1\>, \<sShipName2\>, ... , \<sShipNameN\>)**  
  
**Description**  

Creates the named sobgroup and adds the listed ships to it.  
A shortcut for the [createSOBGroup](FunctioncreateSOBGroup.html) and [addToSOBGroup](FunctionaddToSOBGroup.html) functions. Uses the same syntax as the [addPath](FunctionaddPath.html) function.

  
**Example**  

`addSOBGroup("MyNewSOBGroup", "MyScout1", "MyScout2", "MyScout3", "MyScout4")`

  
**Arguments**  

**\<sSobName\>**: the name of the sobgroup to create and add ships to.  
**\<sShipName1\>** to **\<sShipNameN\>**: the names of the ships to add to **\<sSobName\>**.

  
**Definition**  

function addSOBGroup(sSobName, ...)  
    createSOBGroup(sSobName)  
    for i, iCount in arg do  
        addToSOBGroup(iCount, sSobName)  
    end  
end

  
  
**Related Pages:**  

[User-created Functions](UserFunctionReference.html)

[createSOBGroup](FunctioncreateSOBGroup.html)

[addToSOBGroup](FunctionaddToSOBGroup.html)

[addPath](FunctionaddPath.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/UserFunctionaddSOBGroup?show_comments=0)\]

Nice and useful.

\-- [SunTzu](SunTzu.html) (2006-05-19 04:22:59)

[Page History](http://wiki.hw2.info/UserFunctionaddSOBGroup/history "Click to view recent edits to this page") :: [2006-09-01 13:23:20](http://wiki.hw2.info/UserFunctionaddSOBGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionaddSOBGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1164 seconds
