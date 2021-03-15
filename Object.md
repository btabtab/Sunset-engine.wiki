# Object page

This struct is passed to and tracked by the engine's memory manager.
It is written with flexibility in mind so that the user can easily incorporate their own structure's with the engine.
```c
typedef struct Object
{
    /*
    */
    void* ptr_model_data;
    
    /*
        This points to a structure that will
        give Objects their own data so that
        the user can customize the Object.
    */
    void* ptr_custom_data;

    //Flags
    /*
        Tracks wether or not the object
        should be removed from memory.
            true: keep in memory,
            false: remove from memory
    */
    bool keep_in_memory;

    /*
        This points to a structure that will point to
        a structure so that the user can give Objects
        their own custom flag sets.
    */
    void* ptr_custom_flag_set;
}
Object;
```

***

## member: ```void* ptr_model_data```
```c
void* ptr_model_data;
```
This is the pointer to the data that the engine will use to render it.
It will be user defined in accordance with the renderer if they choose to write their own renderer.

***

## member: ```void* ptr_custom_data```
```c
void* ptr_custom_data;
```
This points to a custom struct from the user that will enable the engine to read it's data based on whatever the user specifies in the interface structs [```c void (*specialProcess)(void*) ```](https://github.com/btabtab/Sunset-engine/wiki/Interface#member-void-specialprocessvoid).

***

## member: ```bool keep_in_memory```
```c
bool keep_in_memory;
```
This will keep the Object in memory, the user will have to write a custom function to free the object from memory so that the system can actually remove it and it's children (if need be).

***

## member: ```void* ptr_custom_flag_set```
```c
void* ptr_custom_flag_set;
```
This will be used only if the user wants to keep track of special flags seperate from [ptr_custom_data](https://github.com/btabtab/Sunset-engine/wiki/_new#member-void-ptr_custom_data).