
What is it:
* Empty the Windows Recyling Bin

What routines does it touch:
* LoadLibraryA
* GetProcAddress
* SHEmptyRecycleBinA

This routine indirectly uses for output:
* WriteFile
* GetStdHandle

Return Values:
* Returns 0 on success.
* Returns -1 if it can't find shell32.dll (source for SHEmptyRecycleBinA)
* Returns -2 if it can't find SHEmptyRecycleBinA in shell32.dll

CLI Syntax:
* midas.exe -EmptyRecyling
