# Simplify the Build System

We need to reduce the complexity of our build system as we move towards .Net 10 Android. 


## Tasks/Targets to Split up 

### GenerateJavaStubs

This is what this task is currently responsible for

1. Generating Java source code for C# calls.
2. Generating the final AndroidManifest.xml
3. A ton of stuff to do with packaging and startup code (grendel can you fill this bit in please).

## Tasks/Targets to Consolidate


## Tasks/Targets to rethink.