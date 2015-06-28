# Common Functions

There are a few common functions which you will find reoccuring throughout the engine. We will call these the **common 3**. These **common 3** functions are **Allocate**, **Initialize**, and **Free**. Although pretty self explanatory, let us go over them here & take the time to discuss the finer points of such common functions:

- **Allocate** is the malloc of the engine. 
  - It will always take no parameters & it will always return a pointer to the structure you are allocating. 
  - All members of the struct will be garbage values upon allocation! **Allocate** does not initialize any members!
  - Everything which is allocated (and not initialized) must be manually freed using C's free function in stdlib.h!
  - It is dangerous to use a structures **Free** function unless the structure has been both **Allocated** and **Initialized**.

- **Initialize** is the constructor of the engine.

# Components

The NGen is divided into various sections:

- [Mathematics](https://github.com/MrNex/NGen/wiki/Mathematics)

- Data Structures

- Rendering

- Collisions

- Physics

- GObjects

- States

- Implementation

- Managers

- Assets

- Loaders