# Binary Search Tree Console Visualization

```
               ___               
              |   |              
        ______| 5 |______        
       |      |___|      |       
       |                 |       
      _|_              __|_      
     |   |            |    |     
   __| 2 |__        __| 11 |__   
  |  |___|  |      |  |____|  |  
  |         |      |          |  
 _|_       _|_    _|_       __|_ 
|   |     |   |  |   |     |    |
| 1 |     | 3 |  | 7 |     | 13 |
|___|     |___|  |___|     |____|
```

## Why

Getting inspired by visualization websites, this project is developed to
visualize Binary Tree on console UI in text-based presentation. Under this form, Binary Tree can be shared straightforwardly in text communication like technical documents, code reviews, or source code documentation, all without the need of images.

Currently the program demonstrates how AVL Tree changes through out insertion and deletion. The output is made with ASCII characters, and can be exported to or imported from a text file for sharing.

## Program Usage

As of v1.0.0, an instruction board is included at every step of the program.

```
+--------------------------------------------------------------------+
| BINARY SEARCH TREE CONSOLE VISUALIZATION                           |
+--------------------------------------------------------------------+
| Please choose one action below:                                    |
|     > [C]reate a binary search tree from random nodes.             |
|     > [I]nsert nodes to current tree.                              |
|     > [D]elete nodes from current tree.                            |
|     > [V]iew current tree.                                         |
|     > [R]eset current tree.                                        |
|     > [E]xport to text file.                                       |
|     > I[M]port from text file.                                     |
|     > [Q]uit.                                                      |
| Please enter your choice: [LETTER] [SPACE] [ARGUMENTS] [ENTER]     |
| Example: "I 1 2 3" to insert 3 nodes, "E tree.txt" to export to fi |
+--------------------------------------------------------------------+
c 10
Creating tree with 10 random nodes: 2 15881 695 -489019 -276403 383064020 0 3998 -269651 2

+--------------------------------------------------------------------+
| CURRENT TREE                                                       |
+--------------------------------------------------------------------+

                           _____                          
                          |     |                         
               ___________| 695 |___________              
              |           |_____|           |             
              |                             |             
          ____|____                      ___|___          
         |         |                    |       |         
      ___| -276403 |___               __| 15881 |__       
     |   |_________|   |             |  |_______|  |      
     |                 |             |             |      
 ____|____            _|_         ___|__      _____|_____ 
|         |          |   |       |      |    |           |
| -489019 |        __| 0 |__     | 3998 |    | 383064020 |
|_________|       |  |___|  |    |______|    |___________|
                  |         |                             
              ____|____    _|_                            
             |         |  |   |                           
             | -269651 |  | 2 |                           
             |_________|  |___|                           
                                      
```

## Project Diagram
```
╭┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄╮
┆                      Main program module  ┆
┆       ┏━━━━━━━━━━━━━━━━━━━┓               ┆ 
┆    ┏━━┫ Program Interface ┣━━┓            ┆
┆    ┃  ┗━━━━━━━━━━━━━━━━━━━┛  ┃            ┆
┆┄┄┄┄┃┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┃┄┄┄┄┄┄┄┄┄┄┄┄┆
┆ ┏━━┻━━━━━━━━┓         ┏━━━━━━┻━━━━━━━┓    ┆
┆ ┃ BST Impl. ┃         ┃ BST Printing ┃    ┆
┆ ┗━━━━━━━━━━━┛         ┗━━━━━━━━━━━━━━┛    ┆
┆                                           ┆
┆               Tree implementation modules ┆ 
╰┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄╯
```

## How to Compile and Run
   
1. **Compile the code**:
   ```bash
   ./build.sh           # Debug
   ./build.sh release   # Release
   ```
   Output directory: `build`

1. **Verify all test cases**:
   ```bash
   ./test.sh
   ```
   (Requires libgtest, libfmt.)

## Technologies Used

| **Description**         | **Technology**                                   |
|-------------------------|---------------------------------------------------|
| **Language**| C, C++, Bash script                                             |
| **Testing Framework**   | Google Test                     |

## Features & Future Enhancements

| Feature / Enhancement                                      | Status      |
|------------------------------------------------------------|-------------|
| Visualize Binary Search Tree (BST) in console UI           | ✅  |
| ASCII-based tree printing                                   | ✅  |
| AVL Tree insertion and deletion visualization              | ✅  |
| Export output to text file                                 | ✅  |
| Read tree content from exported file                                | ✅  |
| Export to various content types                            | ⬜  |
| Implement different BST balancing methods                  | ⬜  |
| Step-by-step tree changes for each operation               | ⬜  |
| Multiple drawing styles for nodes and connections          | ⬜  |
| Support for non-monospaced fonts                           | ⬜  |
| Optimize drawing buffer memory                             | ⬜  |

**Modifications are welcome!**
