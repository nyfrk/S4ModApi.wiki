Welcome to the S4ModApi wiki!

This is the API reference. You probably want to start with the [ISettlers4Api Interface](ISettlers4Api). 

Note this is work in progress! APIs and ABIs may get changed, extended or removed. Please do not link against prerelease builds as their ABI may change and is not maintained for backward compatibility. If you release a mod, make sure that it works with a non-prerelease version of the library.

[Here](HelloWorldPlugin) is a step by step article on how to create your first hello world mod.  



## S4ModApi Reference

Here is a list of functions that are exported by the S4ModApi.dll. Please do not link to functions not listed in this list as they may not be maintained for backward compatibility.

| Function                               | Description                                                  |
| -------------------------------------- | ------------------------------------------------------------ |
| [READ_AT](READ_AT)                     | Read a DWORD safely from memory.                             |
| [WRITE_AT](WRITE_AT)                   | Write a DWORD safely to memory.                              |
| [memget_s](memget_s)                   | Read bytes safely from memory.                               |
| [memset_s](memset_s)                   | Write bytes safely to memory.                                |
| [FindPattern](FindPattern)             | Find a byte pattern in the virtual address space.            |
| [S4ApiCreate](S4ApiCreate)             | Create an interface to the Settlers 4 API that matches your header files. |
| [S4CreateInterface](S4CreateInterface) | Create an arbitrary interface to the Settlers 4 API.         |



