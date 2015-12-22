# EVM 2.0

## Abstract
This EIP proposes upgrading the VM by converting to use a subset of Webassembly (Wasm). Wasm is a new Assembly standard being built for the web. The main advantage of using wasm is performance (both speed and size). The main disadvantage would be the need to port our existing infrastructure to use a new ISA. Most of this EIP is taken from Wasm's [design docs](https://github.com/WebAssembly/design) which should be referenced for futher details.

## Motivation
To truly distinguish Ethereum as the world’s computers we need to have a very performant VM. Currently one of the greatest blockers to raw performance is the VM’s architecture. Being stack based and the 256-bit word size make translation from EVM opcodes to hardware instructions more difficult than it needs to be. With an architecture that provides a closer mapping to hardware the VM will have good enough performance to become truly general purpose and open the door to a much wider array of uses. Also by choosing a common architecture anyone will be able to compile C++/C, Solidity, ect. once and it will run in multiple environments. Running a program directly on Ethereum, a cloud hosting environment or your local machine could be totally frictionless. 

## Specification
Wasm is a kin to LLVM IR and Low Level Instruction Set Architectures (ISAs).  It is an defined as an Abstract Syntax Tree (AST) which has a [textual representation using s-expressions](https://github.com/WebAssembly/design/blob/master/TextFormat.md#official-text-format).  As an  AST it has some higher level semantics than pure hardware ISAs. Including functions and basic flow control. Wasm is not finished a specification and still in flux. This EIP suggest using a subset of wasm to allow us to tailor the semantics to Ethereum. This spec is designed so that the minimum amount of changes a wasm VM would need to be implemented. This should make existing implementations of wasm easy to integrate and provide a way to run Ethereum flavored wasm on a unmodified wasm VM.

A Wasm  module expressed in  s-expressions looks like
```
(module
  (func $add (param $x i64) (param $y i64) (result i64) (i64.add (get_local $x) (get_local $y)))
  (func $sub (param $x i64) (param $y i64) (result i64) (i64.sub (get_local $x) (get_local $y)))
  
  (export "add" $add)
  (export "sub" $sub)
  )
```

Eth Flavored wasm
```
(module
  (func $add (param $x) (param $y) (result) (add (get_local $x) (get_local $y)))
  (func $sub (param $x) (param $y) (result) (sub (get_local $x) (get_local $y)))
  
  (export "add" $add)
  (export "sub" $sub)
)
```

For Ethereum we can  consider each contract as a module therefore we can have an intrinsic modules and we do not need to specify the module’s closure (we leave it now for clarity). Furthermore if we restrict the types to 64 bit then we can eliminate the type information from the locals definition. 

### Difference from WASM

* A local variable limit
* Metering
* Shared memory for `call` returns
* Limit types and functions to i64
* No Datatype conversion
* No select op
* No comma op
* No conditional op
* No need for a explicit module definition

### Metering
Metering can initial be accomplished by injecting the counting code into the AST then passing the modified AST to a wasm VM. Modifying the AST is done by traversing the AST and adding a gas check immediately after each branch condition and at the start of functions and loops. For a more performant  version gas counting could possibly be done at the VM directly. But from [initial trials](https://github.com/wanderer/wast-parser/blob/master/inject.js) injecting gas at the AST level does not greatly affect performance. Since the gas counting code must be protected it would have to be implemented separate module. 

###Ethereum Specific Opcodes

* call_delegate
* call_code
* create 
* gas
* logs 
* suicide
* environmental information (blockhash, coinbase, etc)
* general module imports

The above opcodes should still be used as opcodes but would have to be converted to imported functions if the code was to run on a standard WebAssembly VM. This can be done during the the metering injection. It could also be added to natively to a wasm VM but it is well suited for the module imports.

>The open-ended nature of module imports allow them to be used to expose arbitrary host environment functionality to WebAssembly code, similar to a native syscall. For example, a shell environment could define a builtin stdio module with an export puts. [referance](https://github.com/WebAssembly/design/blob/87bf5b62988eb500583b61b04803264e6c796264/Modules.md#imports-and-exports)

Whether the module system could be used for contracts in general is an open questions. For now we will not use it in favor of using the `CALL`, `CALLCODE` and `CALLDELEGATE` semantics. This could be revisited once wasm has support for runtime `dlopen` like [dynamic linking](https://github.com/WebAssembly/design/blob/f8227ec6a139ca46f6570343cce583e4a0c51ad6/DynamicLinking.md).

### Modified Ethereum operations
Elimination of `PUSH`, `DUP`, `SWAP`, `POP`, `PUSH`, `JUMP`, `JUMPI`

`SUICIDE`, `CALL`, `CALLCODE`, `CALLDELEGATE` now gets the `to` address from memory and are expressions.

### note on CALLs
The module loading system can’t yet support `call` since exported function are only allowed to return one  value and do not have shared memory access. When implementing `SUICIDE`, `CALL`, `CALLCODE`, `CALLDELEGATE` the host environment will have to load the return values into the specified location in linear memory. 

## Abstract Syntax Tree Semantics
For the current full definition [see here](https://github.com/WebAssembly/design/blob/master/AstSemantics.md) I’m only going to post here the core semantics that we are intersted in. For more details see the accompanying wiki. A formal spec such for each opcode will be  worked  out if this EIP  gains Momentum. Currently this EIP suggests limiting the functions to only 64 bit Integer operations.

### Internal Function Calls
Each function has a signature, which consists of: Return types, which are a sequence of value types Argument types, which are a sequence of value types 

WebAssembly doesn't support variable-length argument lists (aka varargs). Compilers targeting WebAssembly can instead support them through explicit accesses to linear memory. The length of the return types sequence may only be 0 or 1
 
Direct calls to a function specify the callee by index into a main function table.
* call_func: call function directly
A direct call to a function with a mismatched signature is a module verification error.

### Integer Operations
* `add`: sign-agnostic addition
* `sub`: sign-agnostic subtraction
* `mul`: sign-agnostic multiplication (lower 32-bits)
* `div_s`: signed division (result is truncated toward zero)
* `div_u`: unsigned division (result is floored)
* `rem_s`: signed remainder (result has the sign of the dividend)
* `rem_u`: unsigned remainder
* `and`: sign-agnostic bitwise and
* `or`: sign-agnostic bitwise inclusive or
* `xor`: sign-agnostic bitwise exclusive or
* `shl`: sign-agnostic shift left
* `shr_u`: zero-replicating (logical) shift right
* `shr_s`: sign-replicating (arithmetic) shift right
* `eq`: sign-agnostic compare equal
* `ne`: sign-agnostic compare unequal
* `lt_s`: signed less than
* `le_s`: signed less than or equal
* `lt_u`: unsigned less than
* `le_u`: unsigned less than or equal
* `gt_s`: signed greater than
* `ge_s`: signed greater than or equal
* `gt_u`: unsigned greater than
* `ge_u`: unsigned greater than or equal
* `clz`: sign-agnostic count leading zero bits (All zero bits are considered leading if the value is zero)
* `ctz`: sign-agnostic count trailing zero bits (All zero bits are considered trailing if the value is zero)
* `popcnt`: sign-agnostic count number of one bits

### Flow Control 
* `block`: a fixed-length sequence of expressions with a label at the end. 
* `loop`: a block with an additional label at the beginning which may be used to form loops
* `br`: branch to a given label in an enclosing construct
* `br_if`: conditionally branch to a given label in an enclosing construct
* `get_reg`: gets a register. We constrain registers to be one byte. Therefor we have 255 registers
* `store_reg`: stores a register.

The `br` and `br_if` constructs express low-level branching. Branches that exit a block or loop may take a subexpression that yields a value for the exited construct. Branches may only reference labels defined by an outer enclosing construct. This means that, for example, references to a block's label can only occur within the block's body. In practice, outer blocks can be used to place labels for any given branching pattern, except for one restriction: one can't branch into the middle of a loop from outside it. This restriction ensures all control flow graphs are well-structured

* `unreachable`: An expression which can take on any type, and which, if executed, always traps. It is intended to be used for example after calls to functions which are known by the producer not to return (otherwise the producer would have to create another expression with an unused value to satisfy the type check). This trap is intended to be impossible for user code to catch or handle, even in the future when it may be possible to handle some other kinds of traps or exceptions.


### [Linear Memory](https://github.com/WebAssembly/design/blob/master/AstSemantics.md#linear-memory)
The main storage of a WebAssembly instance, called the *linear memory*, is a
contiguous, byte-addressable range of memory spanning from offset `0` and
extending for `memory_size` bytes which can be dynamically grown by
[`grow_memory`](AstSemantics.md#resizing). The linear memory can be considered to
be an untyped array of bytes, and it is unspecified how embedders map this array
into their process' own [virtual memory][]. The linear memory is sandboxed; it
does not alias the execution engine's internal data structures, the execution
stack, local variables, or other process memory. The initial state of linear
memory is specified by the [module](Modules.md#linear-memory-section).

  [virtual memory]: https://en.wikipedia.org/wiki/Virtual_memory

### Linear Memory Accesses
Linear memory access is accomplished with explicit load and store operators. Integer loads can specify a storage size which is smaller than the result type as well as a signedness which determines whether the bytes are sign- or zero- extended into the result type.

* `load8_s`: load 1 byte and sign-extend i8 to i32
* `load8_u`: load 1 byte and zero-extend i8 to i32
* `load16_s`: load 2 bytes and sign-extend i16 to i32
* `load16_u`: load 2 bytes and zero-extend i16 to i32
* `load`: load 4 bytes as i32

Stores have an additional input operand which is the value to store to memory. Like loads, integer stores may specify a smaller storage size than the operand size in which case integer wrapping is implied.

* `i32.store8`: wrap i32 to i8 and store 1 byte
* `i32.store16`: wrap i32 to i16 and store 2 bytes
* `i32.store`: (no conversion) store 4 bytes
* `i64.store8`: wrap i64 to i8 and store 1 byte
* `i64.store16`: wrap i64 to i16 and store 2 bytes
* `i64.store32`: wrap i64 to i32 and store 4 bytes
* `i64.store`: (no conversion) store 8 bytes
* `f32.store`: (no conversion) store 4 bytes
* `f64.store`: (no conversion) store 8 bytes

### Local variables
Each function has a fixed, pre-declared number of local variables which occupy a single index space local to the function. Parameters are addressed as local variables. Local variables do not have addresses and are not aliased by linear memory. Local variables have value types and are initialized to the appropriate zero value for their type at the beginning of the function, except parameters which are initialized to the values of the arguments passed to the function. Local variables can be  thought of as registers

* `get_local`: read the current value of a local variable
* `set_local`: set the current value of a local variable

### [Module start function](https://github.com/WebAssembly/design/blob/master/Modules.md#module-start-function)

If the module has a start node defined, the function it refers should be called
by the loader after the instance is initialized and before the exported functions
are called.

* The start function must not take any arguments or return anything
* The function can also be exported
* There can only be at most one start node per module

For example, a start node in a module will be:

```(start $start_function)```

or

```(start 0)```

In the first example, the environment is expected to call the function $start_function
before calling any other module function. In the second case, the environment is
expected to call the module function indexed 0.

A module can:
* Only have at most a start node
* If a module contains a start node, the function must be defined in the module
* The start function will be called after module loading and before any call to the module
    function is done

### Binary Specification
Further attention to the binary encode can be tracked here. Currently wasm only has an early [binary encoding spec](https://docs.google.com/document/d/1-G11CnMA0My20KI9D7dBR6ZCPOBCRD0oCH6SHCPFGx0/edit?pref=2&pli=1).
Its ends up being fairly easy to follow. But not all of the features are relevant to Ethereum so some iteration can be done there. An overview of binary encoding can be seen [here](https://github.com/WebAssembly/design/blob/master/BinaryEncoding.md).

### Rationale
* Faster. [Here are the benchmarks results](https://github.com/wanderer/wasm-to-llvm-prototype/blob/master/results.md). The benchmarks are based of off [wasm-to-llvm-prototype](https://github.com/WebAssembly/wasm-to-llvm-prototype). It compares a Wasm JIT based on LLVM to a EVM JIT which is also uses LLVM.
* Maybe Smaller.  Using the code from the benchmarks I compared the binary size. The results are that WASM was 29% smaller. But there is not enough real world data to be confident of this result. Also It compares handwritten WASM to EVM generated by solidity. 
* Toolchain Compatibility. LLVM front-end.
* A large development base. It is being developed by Mozilla, Google, Microsoft, and Apple. Wasm is already in the Chromium's code base and is targeted to be deployed in all the major web browsers. Which would result in it being one of the most widely deployed VM architecture.
* Furthermore some of Wasm's top [design goals](https://github.com/WebAssembly/design/blob/master/HighLevelGoals.md) are largely applicable to Ethereum  

> Define a portable, size- and load-time-efficient binary format to serve as a compilation target which can be compiled to execute at native speed by taking advantage of common hardware capabilities available on a wide range of platforms, including mobile and IoT.


### Detailed Rationale
#### Rationale For Registered Based ISA.

* Register-based virtual machines are more like actual hardware.
* Easier to JIT
* Although most early computers used stack or accumulator-style architectures, virtually every new architecture designed after 1980 uses a load-store register architecture. The major reasons for the emergence of general-purpose register (GPR) computers are twofold. First, registers—like other forms of storage internal to the processor—are faster than memory. Second, registers are more efficient for a compiler to use than other forms of internal storage. For example, on a register computer the expression (A * B) – (B * C) – (A * D) may be evaluated by doing the multiplications in any order, which may be more efficient because of the location of the operands or because of pipelining concerns. Nevertheless, on a stack computer the hardware must evaluate the expression in only one order, since operands are hidden on the stack, and it may have to load an operand multiple times. More importantly, registers can be used to hold variables. When variables are allocated to registers, the memory traffic reduces, the program speeds up (since registers are faster than memory), and the code density improves (since a register can be named with fewer bits than can a memory location). [Reference](http://www.cpp.edu/~kding/materials/Computer%20Architecture%20A%20Quantitative%20Approach%20(5th%20edition).pdf ) 

*  (Java is stack based.) "Java byte-codes have additional disadvantages. Directly mapping byte-codes onto the underlying architecture is much more difficult than generating machine instructions from an abstract syntax-tree. Code generators that are based on a high-level representation do not have to deal with unfavorable peculiarities of Java byte-codes but can tailor their output towards advanced and specific processor features, such as special purpose instructions, size of register sets, and cache architectures. This is especially true for today's most common RISC processors which are less suited for byte-code's heavily used stack operations. [Reference](ftp://ftp.cis.upenn.edu/pub/cis700/public_html/papers/Kistler96.pdf)
* [The design of the Inferno virtual machine](http://herpolhode.com/rob/hotchips.html)
* [Virtual Machine Showdown: Stack Versus Registers](http://static.usenix.org/events/vee05/full_papers/p153-yunhe.pdf)

#### AST 
* compression benefits "use predictive compression algorithm that allows to encode recurring sub expressions in a program space efficiently while facilitating also fast decoding with simultaneous code-generation. Our compression scheme is based on adaptive methods such as LZW but has been tailored towards encoding abstract syntax trees rather than character streams. It takes advantage of the limited scope of variables in programming languages,which allows to deterministically prune entries from the compression dictionary, and uses prediction heuristics to achieve a denser encoding." [Reference](ftp://ftp.cis.upenn.edu/pub/cis700/public_html/papers/Franz97b.pdf)
* JITing benefits.
* [Notes on better JIT compilers using AST](http://central.kaserver5.org/Kasoft/Typeset/JavaTree/Pt06.html#Head363)

#### 64-bit vs 256-bit
A 64 bit word size would map to real world hardware. Most the time we don’t need 256 bit arithmetic. 256 was chosen to work with 256-bit hashes but we can easily store hash results in memory. Some opcodes such as CALL would have to load the to address from memory. 

## Implementation
While the complete EIP is not implemented many pieces of it are. 

* [EVM vs C vs wasm Benchmarks](https://github.com/wanderer/wasm-to-llvm-prototype)
* [Test Gas injection script](https://github.com/wanderer/wast-parser/blob/master/inject.js). 

There are many Wasm implementations here are a few.
* [wasm-to-llvm-prototype](https://github.com/WebAssembly/wasm-to-llvm-prototype)
* [wasm-jit-prototype; Another LLVM based prototype](https://github.com/WebAssembly/wasm-jit-prototype)
* [the reference implemention in Ocmal](https://github.com/WebAssembly/spec)

## References
* [wams's design docs](https://github.com/WebAssembly/design)
* [googles binary encoding](https://docs.google.com/document/d/1-G11CnMA0My20KI9D7dBR6ZCPOBCRD0oCH6SHCPFGx0/edit?pref=2&pli=1)
* [A Tree-Based Alternative to Java Byte-Code](ftp://ftp.cis.upenn.edu/pub/cis700/public_html/papers/Kistler96.pdf)
* [JavaTrees](http://central.kaserver5.org/Kasoft/Typeset/JavaTree/Pt06.html#Head363)
* [Adaptive Compression of Syntax Trees and Iterative Dynamic Code Optimization: Two Basic Technologies for Mobile-Object Systems](ftp://ftp.cis.upenn.edu/pub/cis700/public_html/papers/Franz97b.pdf)
* [Virtual Machine Showdown: Stack Versus Registe](http://static.usenix.org/events/vee05/full_papers/p153-yunhe.pdf)
* [Computer Architecture A Quantitative Approach (5th edition)](http://www.cpp.edu/~kding/materials/Computer%20Architecture%20A%20Quantitative%20Approach%20(5th%20edition).pdf)
