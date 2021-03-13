This struct is used to attach custom user-processes to the engine to allow for flexibility in how it works.
```c
typedef struct Interface
{
	/*
	The (void*) in the arguments is to be typecast
	to whatever struct for the data that you want to use.
	*/

	/*Takes the width and height of the desired window and it's name.*/
	void (*RenderInitialise)(int, int, const char*);
	/*This will render the application's data.*/
	void (*Render)(void*);
	/*This will handle the input to the game. by
	returning the key pressed as an integer*/
	int (*InputHandle)();
	/*This will be if you want to alter how the application's data is processed.*/
	void (*specialProcess)(void*);
}
Interface;
```
***
```c
void (*RenderInitialise)(int, int, const char*);
```
This function is used to initialise the renderer. The arguments it takes are:
* width of the window,
* height of the window,
* name of the window
***
```c
void (*Render)(void*);
```
This function is used to render the current scene/environment that is being used for the engine. It will also be able to handle particles and any fancy effects that are to be used.
***
```c
int (*InputHandle)();
```
This function will take the current key being pressed and will return an integer, usually one that has an enum configured (for readability reasons).
***
```c
void (*specialProcess)(void*);
```
This will is the main entry point for the user to interact with the engine.