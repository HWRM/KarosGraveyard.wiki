Homeworld 2 : [UserFunctionHW2Path](UserFunctionHW2Path.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**HW2Path()**  
  
**Description**  

Finds the path of the [Homeword2](http://wiki.hw2.info/Homeword2/edit "Create this page") folder. Returns nil if nothing is found.

  
**Example**  

    local path = HW2Path()
    local filename = path..[[data\readthis.lua]]
    local handle = openfile(filename,"r")
    local filecontents = read(handle,"*a")
    closefile(handle)

  
**Notes**  

  - Seems a little hard on HW2. It does a DOS command which causes a shell window to open for a second.
  - It also might not work on all systems. This was tested on windows98 (dos). I don't know if the format of DOS directory outputs varies across platforms. note: tried the "path" DOS command but it doesn't return the current path for some reason  

**Declaration**  
  

    function HW2Path()
    
        execute("dir > dir.txt")
        local handle = openfile([[dir.txt]],"r")
        local filestring = read(handle,"*a")
        closefile(handle)
        local start_of_string
        local count = 65
        while not start_of_string and count < (65+26) do
            start_of_string = strfind(filestring,strchar(count)..[[:\]])
            count = count + 1
        end
        if start_of_string then
            return strsub(filestring,start_of_string,strfind(filestring,[[\Bin\Release]]))
        end
    end

  
**Author**  

  - [TamerLane](TamerLane.html)

  
**Related Pages:**  

[UserFunctionReference](UserFunctionReference.html)

There are 11 comments on this page. \[[Display comments](http://wiki.hw2.info/UserFunctionHW2Path?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionHW2Path/history "Click to view recent edits to this page") :: [2005-02-23 16:22:39](http://wiki.hw2.info/UserFunctionHW2Path/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionHW2Path/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [TamerLane](TamerLane.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0917 seconds
