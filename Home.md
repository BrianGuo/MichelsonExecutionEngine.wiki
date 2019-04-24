# Welcome to the Michelson Execution Engine wiki!

This page will serve as the documentation page for the Michelson execution engine. Any updates to the API should be reflected on this page as well.

## Background - Motivations and Scope of project

Michelson is a low-level stack-based language that is currently used to create smart-contracts on the Tezos blockchain. As of right now, the Michelson parser and interpreter are only defined in the [Tezos client](https://gitlab.com/tezos/tezos), which makes executing Michelson smart-contracts a hassle. Developers are forced to either depend on the Tezos codebase, which is large and can be hard to navigate, or to use an RPC call to execute their smart contracts with certain parameters, which would be incredibly slow.

This project extracts the parser and interpreter from the Tezos codebase and packages it with the dependencies needed, as well as a number of helpful utility functions developed to facilitate the execution of Michelson contracts, using OCaml. The primary motivation of this project is to help facilitate the testing of Smart-contracts in OCaml, but its uses are not limited to testing. 

Developer contributions are welcome!

## Documentation

Hotlinks:
1. [Error Monad, Lwt](#error-monad-and-lwt)
2. [Engine](#engine)
3. [Fileparser](#fileparser)
4. [Context](#context)
5. [Execution Context](#execution-context)
6. [Data Factory](#data-factory)
7. [Types](#types)

### Error Monad and Lwt

Some of the return types in the documentation are of the form `'a` while others are of the form `'a tzresult` and still others are of the form `'a tzresult Lwt.t`. The explanation of these types is as follows:

#### Lwt

[Lwt](https://github.com/ocsigen/lwt) is a library developed to allow for concurrent programming. Lwt allows developers to chain together computation steps so long as each step produces a value wrapped with Lwt.t.

To return an `'a Lwt.t`, you can use `Lwt.return` on the `'a` value.

To unbox an `Lwt.t` value, i.e. to go from `'a Lwt.t` to `'a`, use [Lwt_main.run](https://ocsigen.org/lwt/3.3.0/api/Lwt_main)

To unbox an `Lwt.t` value during a computation chain, use `>>=` (Imported from Tezos_error_monad). 
i.e 
```ocaml 
(* val foo : int -> int -> int -> 'a tzresult *)
foo 1 2 3 >>= fun bar -> Lwt.return bar
```

#### tzresult

the `tzresult` type is the implementation of the [Error Monad in Tezos](https://tezos.gitlab.io/mainnet/tutorials/error_monad.html)

To unbox a `tzresult`, you can simply pattern-match against its outputs, `Ok v` where `v` is of type `'a` and `Error error_list` where `error_list` is of type `error list`, or you can use `Misc.force_ok` and pass in a msg, which displays the msg if the program has an error but otherwise returns the value of the tzresult.

To return a tzresult, you can use `ok` (Imported from Tezos_error_monad), i.e `ok 5` returns an `int tzresult`, or you can use `error` to return an error.

To chain tzresult values, you can use `>>?`, which is the bind function for monads, and which has the signature
```ocaml 
val (>>?) : 'a tzresult -> ('a -> 'b tzresult) -> 'b tzresult 
```

Finally, to interact with `tzresult` and `Lwt.t` together, you can use `>>=?`, which is the bind operation for type `'a tzresult Lwt.t`, and has the signature
```ocaml
val (>>=?) : 'a tzresult Lwt.t -> ('a -> 'b tzresult Lwt.t) -> 'b tzresult Lwt.t
```
### Engine

The engine contains the functions that actually interpret the code. Some of the most important ones are mentioned below:

```ocaml
(** Parameters:
* string - the filepath to the Michelson file
*)
val get_toplevel_and_execute : Context.t -> string -> Execution_context.t -> execution_result

val get_typed_toplevel_and_execute : Context.t -> string -> ('param, 'storage) Execution_context.typed_t ->
param_type:'param ty -> storage_type:'storage ty -> 
(packed_internal_operation list * 'storage) * Context.t

val step_typed : Context.t -> Execution_context.t -> ('bef, 'aft) Program.typed_program -> ex_program_state * Context.t

val step : Context.t -> Execution_context.t -> ex_program_state -> ex_program_state * Context.t

val step_n : n:int -> Context.t -> Execution_context.t -> ex_program_state -> 
ex_program_state * Context.t
```

The functions specified are mostly self-explanatory. The `get_typed_toplevel` and `step_typed` functions allow developers to specify the parameter and storage as typed values, whereas the untyped versions require that the parameter and storage are passed in as nodes. The typed case is preferred during testing, as it allows the ocaml typechecker to catch type mismatches between the fields of the file and the values passed in to the execution context.

### Fileparser

The step functions in the interpreter require a `typed_program` or `ex_progam_state` variable. Both of these are created by parsing the file in a typed and untyped fashion, respectively. The corresponding fileparser functions are specified as such:

```ocaml
(* The String is the filepath to the Michelson file *)
val get_initial_program : Context.t -> string -> Execution_context.t -> ex_program_state

val get_initial_typed_program : Context.t -> string ->
('param, 'storage) typed_t ->
'param ty -> 'storage ty -> ('param, 'storage) typed_program
```

Examples of Fileparser / Engine execution can be found in the [Examples] directory. 
### Context

The Context module contains all of the blockchain-related information that is needed during execution. The interpreter uses this information to execute things like contract creation and Tez transfers. Below is some key information about the context:

```ocaml
type t =
  { 
    block: Block.t;
    origination_nonce: origination_nonce option;
    storage_map: contract_storage Storage_map_mod.t;
    gas: Gas.t;
    block_gas: Z.t;
  }
```
The fields are self-explanatory. The first two aren't interacted with very often, but storage map needs to be initialized, and Gas and Block_gas should be set to desired amounts. The module also provides a default context:

```ocaml
let default_context = {
  block = ([]);
  origination_nonce = None;
  storage_map = Storage_map_mod.empty;
  gas = Unaccounted;
  block_gas = Z.zero;
}
```


#### Transforming the Context
```ocaml
(* the integer is the block gas limit *)
val with_block_gas : int -> Context.t -> Context.t

(* Same as above *)
val with_maximum_gas : int -> Context.t -> Context.t

(* the integer is the number of contracts (i.e. addresses) to initialize. 
Also pertains to regular accounts *)
val init_contracts : int -> Context.t -> Context.t

val initialize_account_balance : index:int -> balance:int64 -> Context.t -> Context.t
```
#### Interacting with the context

```ocaml
(* Given a context and a contract, returns the balance of that contract *)
val get_balance : Context.t -> contract_type -> Tez.qty tzresult Lwt.t

val exists : Context.t -> contract_type -> bool tzresult Lwt.t
```

### Execution context

The execution_context specifies all of the contract-specific parameters needed during the execution of a Michelson contract. The type of the execution context is specified as follows:

```ocaml
type t = {
  source : int;
  payer : int;
  self : int;
  amount : Tez.t;
  parameter : Script.node ;
  storage : Script.node;
}

type ('param, 'storage) typed_t = {
  source : int;
  payer : int;
  self : int;
  amount : Tez.t;
  parameter : 'param;
  storage : 'storage;
}
```
The integers for source, payer, and self represent the indices of these beings inside the context. Other fields are self explanatory. Like the Context module, there is a default_execution_context. The default_typed_execution_context is a function that creates an `Execution_context.typed_t` from the parameter and storage values.

```ocaml
let default_execution_context = {
  source = 0;
  payer = 0;
  self = 0;
  amount = Tez.zero;
  parameter = String (0, "");
  storage = String (0, "");
}

val default_typed_execution_context : 'param -> 'storage -> ('param, 'storage) Execution_context.typed_t
```

### Data Factory

Some of the data types that can act as parameter values or storage values can be difficult to create. Maps and Sets, for instance, are modules that themselves contain other modules. The data factory module contains functions that easily generate data values and nodes. Some of the important functions are listed below:

```ocaml
(* Parameters:
 * 'a ty - this is the type of data you would like to generate
 *)
val generate_data_from_string : 'a ty -> string -> ('a * Context.t) tzresult Lwt.t

val create_data_node_from_ty : 'a ty -> 'a -> Script.node

val key_of_string : string -> Signature.public_key

val key_hash_of_string : string -> Signature.public_key_hash

val union_left : 'a -> ('a, 'b) union

val union_right : 'a -> ('b, 'a) union

val empty_map : key:'a comparable_ty -> ('a, 'b) map

val empty_set : key:'a comparable_ty -> 'a set

val empty_big_map : key:'a comparable_ty -> 'b ty -> ('a, 'b) big_map

(* Parameters :
 * 'a - the key of the map
 * 'b option - the value to be placed in the map; only succeeds if option is Some
 *)
val map_update : 'a -> 'b option -> ('a, 'b) map -> ('a, 'b) map

val big_map_update : 'a -> 'b option -> ('a, 'b) big_map -> ('a, 'b) big_map

```


### Types

The types module provides a simpler way to create `'a ty` objects without having to write annotations. All variants of `'a ty` have been converted to lowercase.

As an example, this converts the code
```ocaml
Pair_t (((Int_t None), None, None), ((Int_t None), None, None), None)
```
to
```ocaml
pair_t int_t int_t
```
The latter case is much more easily understood. As a caveat, type annotations don't work anymore, which is a feature that I intend to support and will create future updates for.

### Printer

The Printer module provides functions that format and print the complicated data structures that users inevitably get from executing code. Specifically, the module includes important functions that print both the stack and the instructions of a Michelson program. The stack functions are listed below:

```ocaml
val print_stack : type stack_ty. stack_ty Script_ir_nodes.stack_ty -> stack_ty Script_interpreter.stack -> unit

val print_ex_stack : ex_typed_stack -> unit

val print_instructions_descr : ('bef, 'aft) Script_ir_nodes.descr -> unit

val print_instructions_lambda : ('bef, 'aft) Script_ir_nodes.lambda -> unit

val print_node : Michelson_v1_primitives.prim Micheline.canonical -> unit

val print_data : type a. a Script_ir_nodes.ty -> a -> unit
```