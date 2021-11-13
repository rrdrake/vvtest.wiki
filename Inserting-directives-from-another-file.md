In a header directive section, the directives from a second file can be inserted into the current file.  For example, consider a file called `incl.txt` with contents
```
#VVT: link : somefile.txt
#VVT: copy : otherfile.dat
```
Then the directives in this file:
```
#VVT: parameterize : np=1 4
#VVT: insert directive file : incl.txt
```
would be processed as a file with these header contents
```
#VVT: parameterize : np=1 4
#VVT: link : somefile.txt
#VVT: copy : otherfile.dat
```
Relative file path names are relative to the file using the __insert directive file__ specification.