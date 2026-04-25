This set of screen captures shows the startup sequence and some of the features of the class viewer.
The **UDRA** debug shows along with it to give context of what is going on when a click or option is selected.

The debugger is built into the class viewer and is active since most of the functional failures 
are related to improper setup or lack of clear understanding on how the options work.

When I started to use this program since I needed some of the features to maintain the classes created for my use, this was my state.
While the level of knowledge has improved, there is functionality that is still unknown and undiscovered.
As I further use this program and discover useful features, I will document them as I get a chance.

## 
Below shows that when I brought up the class viewer, the application was started on Clarion version 12.

![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_001.png)
## 
The below screenshot shows that I changed to Clarion version 11. 

![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_002.png)
## 
This image shows the selection dropdown for the categories selection.

![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_003.png)

<!--
## 
![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_004.png)
-->

## 
There is a category that gets automatically set up for all ABC-compliant classes.
If it contains **!ABCIncludeFile[(\*)]** in the source file, then it is defined as an ABC-compliant class.

![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_005.png)

## 
Below is a sample of an older class and the same class located in two places in the directories searched for classes.
The **GlobalClass** is the older class, and the **rybGlobalClass** is the duplicated class in two directories.
The **CriticalSection** is the root class for the global class and hovering the cursor over the line
gives you the directory where that specific class is located.

The category selected (**\_RYB\_**) can be selected and is defined when you put the associated keywords 
in the source class files.
The **!ABCIncludeFile[(\*)]** was defined by Clarion to show ABC-compliant classes.
The **!Category(\*)** is a keyword defined by the original author to be able to group categories of classes.
The **!ClassIncludeFile[(\*)]** is defined as a new keyword inferred for a future use that is currently not defined.

![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_006.png)
## 
Hovering over the "All Classes" headers gives you options to restrict your category searches.
Very useful when searching between ABC-compliant classes and non-ABC-compliant classes.

![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_007.png)
## 
Again, hovering over a line gives you the location and name for the file that contains the source line.

![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_008.png)
## 
Here is the hovering again, showing the file name and location and the number of the source line.
There is also a pointer to where the file name displays itself without the hovering with the cursor pointer.

![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_009.png)


##

[Code](https://github.com/RobertArtigas/DEVUNA__IDE__) 
[Wiki](https://github.com/RobertArtigas/DEVUNA__IDE__/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

Anyone may so arrange his affairs that his taxes shall be as low as possible; he is not bound to choose that pattern which will best pay the Treasury. There is not even a patriotic duty to increase one's taxes. Over and over again the courts have said that there is nothing sinister in so arranging one's affairs as to keep taxes as low as possible. Everyone does so, rich and poor; and all do right, for nobody owes any public duty to pay more than the law demands. <br/>
**- Judge Learned Hand**<br/>
**Chief Judge of the U.S. Court of Appeals for the Second Circuit** <br/>

