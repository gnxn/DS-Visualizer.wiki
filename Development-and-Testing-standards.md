# Development process
--------
The following is required to compile the program. The script will produce a 
```
source env_setup.sh
```

## Project Structure 
.
├── build
│   └── config.mk
├── env_setup.sh
├── Makefile
├── README.md
└── src
    ├── Graph
    │   ├── Graph.cpp
    │   └── Graph.h
    ├── Graphics
    ├── main.cpp
    ├── Test
    │   └── GTest
    ├── Tree
    │   ├── BST.cpp
    │   ├── BST.h
    │   ├── Node.h
    │   └── Tree.h
    └── Util
        ├── Utilities.cpp
        └── Utilities.h

All tests and source code are compiled under src, all object files and dependency files are moved to a separated folder during submission. 
-----------
## Testing 
### GTest
Google-test is needed to produce unit testing for a local Linux environment, for this to be produced, more is to be done for the Makefile structure to make sure the compile binary is in the correct folder for execution. 
### Valgrind 
Valgrind is needed to perform memory checks. 
### Automation testing
Prefer to use python to facilitate an automated testing and modular development and testing. 

# Submission process
Every pull requested is guarded from force merge and merging without peer consent and compile check. All automated testing checks will be added to the workflow to specifically check for broken build. 

## Development branches 
* $TOPICS-src (eg. trees-src) 
** These branches are to be working branches for Graphics, Tree, Graph, Util, etc. These are used for adding source code that need to be tested. 
* $TOPCIS-test (eg. trees-test) 
** These branches are meant for developers to designed automated/manual test cases to ensure the added source code indeed does what it does. 

## Submission Message 
### Template (In case of a 
1. Brief introduction of what this PR is trying to accomplish 
2. Detailed explanation of the implemented feature/fix 
3. Detailed list of testing that is done to the implementation to ensure the working state

