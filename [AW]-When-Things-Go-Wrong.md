There are a few things that can go wrong.
Your class location search parameters in the **IDE** are not set up or not set up correctly or completely.
You have the same class or older versions of a class in multiple locations where you are searching.

Where the environment is set up incorrectly, you can look at the IDE for these locations and 
look into the built-in debug areas [**CtrlShiftQ**](https://github.com/RobertArtigas/DEVUNA__IDE__/wiki/%5BAQ%5D-Ctrl-Shift-Q)
and [**CtrlShiftR**](https://github.com/RobertArtigas/DEVUNA__IDE__/wiki/%5BAR%5D-Ctrl-Shift-R)
to help figure out what might not be correct. 

Normally, the latest version of the class is kept, and everything else is removed.
This is where the class viewer can be useful.
Your duplicate classes can be found with locations so you can determine what you
need to keep and what you need to delete.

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

<!--
## 
![A](https://github.com/RobertArtigas/DEVUNA__IDE__/blob/main/wiki/ClassViewer/ACV_A_007.png)
-->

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

"Imagine that the option you’re currently leaning toward simply vanished as a feasible alternative. What else could you do?" <br/>
 <br/>
Why this question helps: A very common decision-making trap is “narrow framing,” which means we get stuck in one way of thinking about our dilemma or we fail to consider other options that are available to us. By forcing ourselves to generate a second alternative - we CANNOT do what we originally thought - we can often surface a new insight. <br/>
**- Dan and Chip Heath** <br/>

##