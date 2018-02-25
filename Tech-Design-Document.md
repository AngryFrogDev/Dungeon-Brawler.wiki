# Code Style

Why should we care about code styles? Isn’t it enough that our code works? Well there are a couple of reasons to care about our code styles. 

The first is **consistency**. Any large code base with multiple team members should looks as if only one programmer wrote it. As a consequence source code revision will be more comfortable.

The second reason is better **code readability**. If all the programmers follow the same style, the code will be easier to read, which is key.

Our code is going to be based on the following guidelines:

## Naming conventions
Every name should attempt to **describe the purpose** of the piece of code, what it does. If it is too hard to describe it with a short name, it is suggested to divide the code into more specific parts. This is specially important in functions. 

### Variables
Variables will be written following the **snake_case** style:
```c++
char       character = 0;
int        integer = 0;
float      floating_point = 0.0f;
double     long_double = 0;
uint       undigned_int = 0;
bool       boolean = false;
enum_type  e = enum_type::null;
pointer*   p = nullptr;
SDL_Rect   r = NULLRECT;
SDL_Color  co = NULLCOLOR;
iPoint     ip = NULLPOINT:
fPoint     fp = NULLPOINT;
```

### Enums
Enums names will also follow the **snake_case** style:

While enum items will be written in **all caps**. It is mandatory to include a DEFAULT variable corresponding to 0 for initialization.

### Defines
Defines will be written in **all caps** with an **underscore** between words:
```c++
#define GLOBAL_SOMETHING
```
Class Defines should begin and end with **two underscores**.


### Structs
Structs will be written following the **snake_case** style:
Variables inside structs should follow the standard variable style.

```c++
struct example_struct;
```

### Classes
Classes will be written following the **PascalCase** style: 

```c++
class RyuCharacter;
```

If the class is a module it must be prefixed with md_

```c++
class md_Window;
```

### Functions
Functions will be written following the **camelCase** style:
```c++
mdAudioEngine::playSound(bool is_enabled){
[...]
}
```
### Files
Files will be written following the **kebab-case** style:

### Branches
Branches will be written following the **kebab-case** style:

## Initialization
All variables must be initialized unless there is a **very strong** reason not to do so. This is especially important with pointers. There are no excuses for not initializing a pointer with nullptr.

## Comments
Code should be written **focusing on making it easy to understand** without the need of comments. Nevertheless, **comments are always helpful** and is it advised to use them to clarify or explain as much as needed. It is recommended to **use them in the header** of functions as the comment will be displayed when hovering over the function in visual studio.

## Brackets
The first bracket must go in the same line than the function/loop/conditional… 


[<- Previous Page](https://github.com/AngryFrogDev/ProjectII/wiki/Art-Bible) | [Home](https://github.com/AngryFrogDev/ProjectII/wiki/) | [Next Page ->](https://github.com/AngryFrogDev/ProjectII/wiki/QA-Plan)