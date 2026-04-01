
**Documentation Handling**

Where to put docs (both user and developer)
* Folder Names (to create in docs folder):
  * Class Specs:
    * General explanation about the individual classes
    * Add Initial class designs and specifications for easy understanding
  * README:
    * 3rd party folder directions & Additional STL/SDL libraries

Where to put API documentation
* They will be created and stored in the company GitHub wiki.

**Coding style**
* Source code:
  * Use doxygen to document functions.
We will document our function as we would for CSE335 to understand what to expect from the functions. Ex:

<pre>cpp 
/** 
 * (What the function does) 
 * @param (variable name) (what it stores) 
 * @return (what’s expected to return) 
 */ 
</pre>

* Inline comments
  * Test Case documentation about the edge cases and how to use them
  * Mark using AI if used to generate

* Variable and function name formats
  * Code Style: Clang Format
  * Variable name: mCamelCase
  * Function name: PascalCase
  * Global Variables: FULL_UPPERCASE
  * Libraries: lowercase
