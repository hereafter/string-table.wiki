A simple developer [command line tool](https://en.wikipedia.org/wiki/Command-line_interface) to extract string table from native dlls. Strings then could be easily searched.
***

**SYNTAX**

`STRINGTABLE [drive:][path][filename]`

  * [drive:][path][filename]

       Specifies drive, directory and file name to a dll file


**EXAMPLE**

The following example walks through the steps to search "Pin To Task" id in the Windows shell dll.

1. open command prompt at a working directory

![image](https://user-images.githubusercontent.com/1483954/210475727-5f15eda2-9d42-4c8f-9aa7-e4ac0095edb9.png)

2. copy a dll to inspect 

`copy %windir%\System32\shell32.dll .`

![image](https://user-images.githubusercontent.com/1483954/210475862-0450da08-0a55-4eb6-8d73-a76449580d91.png)

3. Use "StringTable" command

`stringtable shell32.dll`

The command prompts 2506 strings extracted. 
use 

`dir` 

to verify a csv file is created in current directory.

![image](https://user-images.githubusercontent.com/1483954/210476025-8b39c0a8-5d3d-4730-8296-593aa60758e6.png)
