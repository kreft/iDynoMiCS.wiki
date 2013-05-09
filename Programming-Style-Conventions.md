As in any programming, adopting a consistent style makes many things far easier:
* collaboration
* debugging
* development

to name a few. iDynoMiCS is predominantly Java-based, and so we try as much as possible to stick to conventional Java style. Useful references include [Oracle](http://www.oracle.com/technetwork/java/codeconvtoc-136057.html) and [Eclipse's in-built formatter](http://help.eclipse.org/galileo/index.jsp?topic=/org.eclipse.jdt.doc.user/reference/preferences/java/codestyle/ref-preferences-formatter.htm). _The Practice of Programming_ by Kernighan and Pike is a good read for anyone looking to improve their general programming technique. Occasionally it may make more sense to adapt elements of this style to our particular needs. The relative merits of exact details are of secondary importance - the crucial thing is to be consistent. The purpose of this page is to lay out general guidelines for how iDynoMiCS should be written. Please try to stick to these as closely as possible, and if you notice any significant deviations then either recode them (if you feel comfortable doing so) or flag them as a problem in the Issues tab.

# Loops
The standard form of iterating through a `for` list in Java is  
`for (initialization; condition; update) {   
    statements;   
}`