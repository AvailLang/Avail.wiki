Avail is a multi-paradigmatic general purpose programming language whose feature set emphasizes support for language construction. Avail comprises a language virtual machine and a standard library. Both are released under the [3-clause BSD license](https://en.wikipedia.org/wiki/BSD_licenses#3-clause_license_.28.22Revised_BSD_License.22.2C_.22New_BSD_License.22.2C_or_.22Modified_BSD_License.22.29).

Features of Avail
-----------------
* A modular, dynamic, unrestricted grammar supported by an efficient compiler that concurrently explores all possible parse in pursuit of a semantically unambiguous interpretation.
  * Full support for user-defined lexers. Each lexer may speculate multiple possible local token sequences, and the token sequences of all lexers are used to supply tokens to the parser.
  * Full support for user-defined parsers (called macros). Parsers are polymorphic, operate on abstract syntax trees, and can manipulate the scope stack, introduce definitions, enforce semantic rules at incomplete checkpoints, and produce arbitrary phrases.
* An infinite algebraic type lattice that confers a distinct type upon every distinct value — e.g., the type of `5` is `5's type`, which is different from `6's type` — and a static type system capable of leveraging every feature thereof.
  * Deep intrinsic support for a rich collection of immutable types, including tuples, sets, maps, functions, and continuations.
  * Automatic memory management capable of coalescing equivalent immutable values.
  * Efficient multiple dispatch for all named operations: all parameters participate equally in the selection of the most specific method to invoke, leading to a post-object-oriented paradigm.
* A concurrency model whereby lightweight threads are multiplexed onto a pool of native threads and managed by a time-slicing, priority-driven preemptive scheduler. Locks are automatically elided for accesses of values that are visible only to a single lightweight thread.
  * Fully asynchronous I/O: no Avail thread is ever blocked waiting for an I/O event.
  * Reified immutable continuations that support resumable exceptions, computational backtracking, and general coroutines.
* A module system that supports hierarchical encapsulation, method renaming, and asset bundling.
* A universal serialization framework that supports even functions, continuations, and lightweight threads.
* Sincere and model-complete introspective facilities.
* A mechanism for observing expressions rather than values, thereby enabling a novel method of efficient, transactional change propagation that is more natural and powerful than the observer pattern or functional reactive programming.
* An optimizing dynamic translator that supports type inference, function inlining, and de-optimization.
* Bidirectional foreign function interface to Java.
* An integrated development environment (IDE) (called Anvil).