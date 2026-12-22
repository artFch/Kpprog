# 🔤 Kpprog: word frequency counter

Coursework in C: counts how often each space-separated word occurs in a text file.

```bash
gcc main.c calcfreq.c str.c -o freq
./freq input.txt new_output_file
```

Results are printed to the console. The second argument must be a file that does not exist yet; it is created but left empty.

> Unfinished: the usage text mentions LZW compression, which is not implemented. A missing input file is not handled.
