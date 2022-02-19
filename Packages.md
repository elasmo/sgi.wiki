# inst
`inst` is a command-line tool for managing software on IRIX. Packages ("distributions") come in the form of files ending with the `.tardist` extension. These files are `tar` archives which contain specially crafted binary files, along with a human-readable manifest. The `inst` program can be invoked without arguments to display a selection menu, or can be used directly from the CLI. 

One can for example directly install a `tardist` file either by:
```
inst -f <foo.tardist>
Inst > go
``` 

Or by invoking:
```
inst
Inst > from foo.tardist
Inst > go
```