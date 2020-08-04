One can tell @coqbot to generate a shorter version of a single Coq file reproducing its original bug.
To do so, you can write a comment of the form `@coqbot: minimize` immediately followed by a bash script compiling the buggy file with `coqc`. The script must be surrounded with triple quotes.

For example:
````
@coqbot: minimize
```
opam install -y coq-ext-lib
eval $(opam env)
mkdir temp
cd temp
wget https://github.com/coq/coq/files/4698509/bug.v.zip
unzip bug.v.zip
coqc -q bug.v
```
````