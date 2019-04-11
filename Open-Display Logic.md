
## Rundown of Ideas

The ideas, paraphrased from #6, are the following:

#### Mechanic 1

When opening, the buffer cache in sessionStorage is consulted. If the buffer is in there and it's valid, then that buffer is loaded in the current window (if the current window has an unwritten buffer, there is a vim error and the change doesn't happen). If the buffer is not there, it's created with a new command in a separate window and the issue/board is loaded into it.

#### Mechanic 2

Another plan is to always open boards in split windows. Then we can offer two commands: one that opens the issue in a new split window, or one that opens the buffer in the current window. That way users can browse boards and jump back and forth when browsing issues from a board view.

#### Mechanic 3

The second plan is to have everything open in the current window by default, and have extra commands to open/display in a new split window. There might also be some command that you can pipe the original command into that displays whatever the argument's buffer is in a new split window. After doing some research a command like that came up, by writing (`sbuffer [N]`). 

## Verdict

After some consideration, I decided to come up with a plan that would offer the most flexibility. This plan is such:

* Use the idea from Mechanic 3 and have the "IsSplit" passed into the `python.boards.open.JiraVimBoardOpen()` and `python.issues.open.JiraVimIsuseOpen()` functions. The value of the boolean is then used to send a `buffer` or a `sbuffer` command.
* We would have two functions for each of the Board and Issue openings, that push different values into the `open` python code.
* ~~By **default**, the boards open **in a new split window**, and the issues open in the **current** window. You can use whichever command you like when mapping.~~ **EDIT**: It doesn't make sense to talk about defaults in this case, since we are having two separate functions. This was made in the context of a future buffer -> issue transition, but that is out of the scope of this wiki.

The reasons for this design include flexibility. The user can now *manually* select which functions he would like to use in his mappings. 

