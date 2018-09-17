Welcome to the Unix-and-Shell-Programming-16CS33 wiki!
## # COMMAND NAME
### bzcat 
## OPTIONS
# 1. -z --compress
* The complement to -d: forces compression, regardless of the invocation name.
![](https://github.com/AishHiremath1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%20z.PNG)
***

# 2. -t --test
* Check integrity of the specified file(s), but don't decompress them. This really performs a trial decompression and throws away the result.
![](https://github.com/AishHiremath1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%20t.PNG)

***

# 3. -f --force
* Force overwrite of output files. Normally, bzip2 will not overwrite existing output files. Also forces bzip2 to break hard links to files, which it otherwise wouldn't do.
bzip2 normally declines to decompress files which don't have the correct magic header bytes. If forced (-f), however, it will pass such files through unmodified. This is how GNU gzip behaves.
![](https://github.com/AishHiremath1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%20f.PNG)
***


# 4. -k --keep
* Keep (don't delete) input files during compression or decompression.
![](https://github.com/AishHiremath1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%20k.PNG)
***

# 5. -s --small
* Reduce memory usage, for compression, decompression and testing. Files are decompressed and tested using a modified algorithm which only requires 2.5 bytes per block byte. This means any file can be decompressed in 2300k of memory, albeit at about half the normal speed.
During compression, -s selects a block size of 200k, which limits memory use to around the same figure, at the expense of your compression ratio. In short, if your machine is low on memory (8 megabytes or less), use -s for everything. 
![](https://github.com/AishHiremath1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%20s.PNG)
***
