# Debugging  

`-g` builds a program with the wap file and line each statement's code comes from, written as DWARF, the debug  
information native debuggers read:  

    wap build --wasm -g app.wap          # app.mod.wasm carries the lines  

A debugger running the module then names wap lines and stops at them: lldb or gdb through `wasmtime run -D debug-info`  
break at `b app.wap:12` and step from statement to statement, a trap's backtrace says `at app.wap:12`, and browser  
devtools with a DWARF extension show the source. A debug build runs exactly as a plain one.  

<!-- internal notes, not part of the language:  
# in theory wasp could be debuggable inside chrome https://developer.chrome.com/blog/wasm-debugging-2020/  

# [[wasm]] tool conventions  

https://github.com/WebAssembly/tool-conventions  

# dwarf  

custom sections contain dwarf in binary format which can be translated to text using llvm-dwarfdump  

.debug_info  
.debug_loc  
.debug_ranges  
.debug_abbrev  
.debug_line  
.debug_str 0-terminted strings  

# source map  

{"version":3,"sources":["source.wasp""],"names":[],"mappings":"qeAOA,…"}  

the parser is available here:  

https://github.com/bmeurer/wasm-source-map  

WASM_LINKFORSHARED_DEBUG="-gseparate-dwarf --emit-symbol-map"  
-->  