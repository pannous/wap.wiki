# The wap command  

`wap app.wap` runs a program; `wap "2+2"` runs a line of code (4); `wap help` lists every command, and a command followed by `--help` or `-h`, `wap rename --help`, shows its own usage.  
`wap '2+3'` runs code too, even when it starts with a command's name as a variable: `wap 'lower = "abc"; lower'`  
gives "abc", not the `lower` command.  
`wap -` (or `wap <compiler> - out.wasm`) reads the program from standard input: `echo 'print 1' | wap -`. Code given in  
place of a file, on the command line, from standard input or in the console, runs in the current folder, and its  
errors name only the line: `line 1:5: this text is never closed`.  

```sh
wap app.wap              # run it
wap build app.wap        # the executable app, with the runtime.wasm and modules/ it loads beside it
wap build --site page.wap  # the page as a static site, site/ beside it (--site=<folder>), any static host serves it
wap dev page.wap         # serve a page, reloaded when it changes
wap serve app.wap        # serve its page and routes
wap app page.wap         # show its page in a window of its own (macOS web view)
```

`wap build` makes a standalone executable (no wap needed to run it), with the modules it loads at run time beside it;  
`--wasm` makes the WebAssembly modules instead (app.wasm, app.full.wasm, app.mod.wasm). <!-- `wap build` detects the kind of program, so a page program builds into an app  
that shows its page, and a program with routes builds a server; no option word. -->  
`--wasm`'s compile gives three modules:  
- `app.full.wasm`: the program with wap's whole runtime copied in front of it, as compiled  
- `app.wasm`: that one trimmed: what the program never reaches of the runtime is dropped and the rest optimized, by  
  Binaryen's `wasm-opt` (`brew install binaryen`). `--trim=unused` only drops, `--trim=none` keeps it as compiled  
- `app.mod.wasm`: the program alone, importing the runtime from `runtime.wasm` (beside wap), which a host instantiates  
  once and shares between programs; wap runs it so, as the browser playground does  
A plain run (`wap app.wap`, `wap run app.wap`) writes no files.  
An executable calls C functions as wap does (`use c`, `use sqlite3`): it carries their signatures, which the compiler  
keeps in the module, and loads the library where it runs.  
<!-- a page program's build also writes app.wasm for a web page, with the modules it imports as .wasm files beside it -->  

## Formatting  

`wap format app.wap` writes the one canonical layout of wap code in place; give it files or folders.  
`wap lint` is the same command.  
`wap fix app.wap` is like format, and applies the structural suggestions to the file; `wap beautify` is the same command.  
Its suggestions are wap's default rules: each other spelling of a word written as the canonical one (`import` as  
`use`, `×` as `*`), and a module used by its path named by its dotted name (`use "../kernel/terms.wap"` as `use  
kernel.terms`).  
`wap apply style.wap app.wap` applies only a rule file's rules, in place, comments and layout kept: each `rule old =>  
new` rewrites what the compiler reads, never mere text, and `canonical words` or `canonical uses` names one of the  
default rules. Without a file or folder it writes nothing and lists what it would change in the project; name `.` to  
write it. `wap fix rules` is another word for it; `wap format rules style.wap app.wap` also lays the file out.  
A rule whose hole names a type, `rule $x: int * 2 => $x + $x`, changes only the sites of that type.  
`wap optimize app.wap` strips unused functions, constants and uses.  

```sh
wap format samples            # rewrite every .wap file below samples/
wap format check app.wap     # only list what would change: app.wap:3: layout: <rule>, exit 1 if anything would
wap format check --since origin/main app.wap   # only the lines changed since origin/main: a branch's own
wap format hash-comments a.wap   # also turn // comments into # comments
wap fix app.wap              # the layout plus the best-practice rewrites (// comments become #)
wap fix check app.wap        # only list what fix would change: app.wap:2: fix: x = 2 * 3
wap apply style.wap          # list what style.wap's rules would change in the project, writing nothing
wap apply style.wap .        # write it
wap format help               # the usage
```

The layout: tabs, `name: value` (a parameter's type too: `area(width: int, height: int)`), every binary operator  
spaced (`x = a + b * 2`), one space after a comma, list separators as written. A line wider than 120 columns is laid out on  
several: each block on it, `{ … }` of a `try`, `catch`, `if` or function, is written one statement per line,  
the outermost first, until every line fits. Formatting never changes what a  
program means: whitespace can be meaning in wap (`f it-1`, `1 -1`), so every change is checked by parsing before  
and after, and one that would change the program is left out. A file that does not parse is reported and kept.  

Soft hints come with every run but never fail it: abbreviations (`cnt` → count) and `//` comments (`#` reads better; `//` is a  
comment, integer division is `/!` or `÷`); a hint that `wap fix` resolves names that command with the file. Only wap files are changed: `.wap` and `.wasp` files and scripts whose  
first line is a `#!` line running wap. Folders named `golf/` are skipped (code golf counts bytes).  

The options are words, not `--flags`: see the [[style guide|style-guide]].  

## Uses and renames  

`wap usage word [file|folder]` lists every place the word is defined or used, as `file:line:col` with `definition` or  
`use`; the place is the current folder by default. The compiler's own binding decides what a name means, so overloads  
and a local of the same name are told apart: each definition and its uses are a group, the groups divided by a blank  
line. `--at file:line:col` keeps only the group written at that place.  
`wap rename word new [file|folder]` writes the new word at exactly those places and touches nothing else: comments and  
layout stay. It renames every group of the word unless `--at` names one.  

```sh
wap usage area app.wap                 # app.wap:2:1: definition, app.wap:8:10: use, …
wap usage --at app.wap:3:1 area src   # only the overload written at line 3
wap rename area size                   # in every .wap file below the current folder
```

A word written nowhere is said and fails; a file that does not compile is named, and then nothing is renamed.  

## Warnings  

`--no-hints`, `--warnings=<level>` and `--strict[=<level>]` choose which warnings show and which fail: [[warning]].  

## Options  

`wap help options` lists them, each before the command or file: `--no-window` (no window: a painting is written as a  
PNG), `--mute` (no sound), `--heap-mb <n>` (the heap in MB, one size that never grows, 2048 by default; a program  
collects from its own code: [[library-collector]]), `--no-gc` (no collector: a run stops once it has allocated the heap), `--no-hints`, `--lib <folder>` (compile with that  
lib/), `--backtrace`, `--profile`; `wap fuel <steps> app.wap` counts steps. A CI machine runs with `--no-window  
--mute`. Everything else a program chooses is written in the program, never in an environment variable.  

## Build modes  

A word before the program picks the build mode, as C's `-O` levels do: `wap release app.wap`.  

| mode | errors name their file:line | numbers | built module |  
|---|---|---|---|  
| `debug` (the default) | yes, in used files and library modules too | exact | optimized |  
| `release` | no | exact | optimized |  
| `fast` | no | ints wrap at 64 bits, no runtime checks | optimized |  
| `small` | no | exact | smallest (`wasm-opt -Oz`) |  
| `proved` | yes | exact | optimized, built only once every condition its types leave is proved |  

`wap fails.wap` says `index out of range … at fails.wap:5:2`; `wap release fails.wap` says the same without the  
place. `wap proved app.wap` refuses a program whose types leave a condition to be checked when it runs,  
naming the first, as `wap verify --strict` does. `--fast` is an older spelling of `wap fast`.  

## Exit status  

A program prints its result, `wap "2+2"` prints 4, and exits with 0. A failed run exits with 1, and `exit 42` sets a  
status of its own.  

A program that is a function of one value takes what is piped into it: `wap "2+2" | wap "square"` prints 16.  

## Other programs  

`exec("sh", "ls -l")` runs a command (without a shell) and gives what it printed; a failing command is an error with its  
exit status.  

## Sandbox  

`wap --sandbox program.wap` runs a program you do not trust, as hosted programs run: it reaches the network  
(`fetch`), but writes files only inside the state folder (the working directory, `..` and symbolic links refused) and  
starts no process, sound player, MIDI sender or C library. A refused word is the error "capability denied", naming  
the flag:  

```text
exec("sh", "echo hi")      // os.exec needs the process capability, which wap --sandbox does not grant
write(../x.txt, "a")       // writing ../x.txt through ..: … only inside the state folder
```

## Proofs  

A build searches no proof; `wap verify file.wap` tests and proves the file's [[law]]s ([[proof]]), apart from the  
build, alongside it or later, and what it finds never stops a build. A run or build of a file with laws looks for the  
file's certificate, which `wap verify` writes, and says `file.wap is not certified: wap verify file.wap` where there is  
none or the file has changed since; the run goes on. It prints each law's verdict, then the  
conditions left to be checked when the program runs, then one line of what the verdicts rest on: the axioms the laws  
rest on, the kernel's claims, and the kernel's files, which check every proof. `wap verify --strict` exits 1 on anything  
not proved. `wap verify file.wap out.wasm` also compiles the program to out.wasm without the checks of the conditions  
it proved. `wap verify --lean out.lean file.wap` also writes what the kernel accepted as a Lean file, for a second  
check by Lean. `wap verify` uses the certificates its proofs need, of the types module, of the modules the program  
uses and the program's own, and writes a certificate for each proof it had to find: a law whose certificate holds, the  
law and everything it rests on unchanged, is taken without searching. `wap verify --all` checks every law of the  
program and of the modules it uses, not only those its proofs need. `wap verify --again` trusts no certificate: it  
discards the ones there are, proves everything anew and writes fresh ones. `wap build --certificates` proves what it compiles  
and writes the certificates of all of it. wap comes with the certificates of its types module, signed by wap's key. A  
certificate file that is missing, or not signed by that key, is named in one line, and those proofs are searched.  
Every verdict is the same with certificates as without them. `wap check` and `wap trust` are other words for `wap  
verify`.  

