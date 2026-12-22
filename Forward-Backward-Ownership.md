# Forward and backward ownership

GD44 follows a stringified token from where it is built to where it is used. With `S(x)` defined as `#x`, pp.c 388–389 gives the quoted token one interner ID for its value and a second for its quoted spelling. The bytes it keeps live in the interner's arena, so both temporary buffers can be freed. The token can then go back through rescanning at 579, be collected into a later macro argument and reach the child expansion at 590.

Two original obligations now have reviewed written proofs. A waiting parent keeps its payloads and the slots outside its child's output (03b). On every ordinary return the child supplies exactly the emissions it performed, in order, including on failure (03c). Three independent reviewers accepted both proofs after corrections. Gross and net premise elimination are two at subdivision level and zero at parent level.

The Fil-C checker establishes a narrower result. A new shared statement describes the actions and alternatives. An independent reader recomputes each transition, rechecks every predecessor and the reconstructed inductive invariant, and rejects 44 semantic alterations. Writing still connects the actual C program to the checked states.

Original 03a remains open. So do P03, the five-obligation dependency cycle and two of the five 12b components. The next step is the decimal length at pp.c 301–302: show that it fits the initialized byte range the hash reads, or that the path stops safely first.

The exact implementation passed all 27 mandatory gate executions across three independent builds, seven separate safety checks, nine release-local gates and six restored archive replays. Compiler behavior is unchanged. Four physical target qualifications and external assessment remain outstanding.

See the [GD44 assessment](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd44/report.md), [premise ledger](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd44/ledger.md), [100 answers](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd44/answers.md) and [qualification](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd44/qualification.md). Read the storage policy before running the [guarded replay](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd44/reproduction.md).
