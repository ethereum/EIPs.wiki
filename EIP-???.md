Rename `CALL`/`call` to `INT`/interrupt in all canon material.

### Rationale

Getting people thinking in terms of interrupts should make one of two things happen: if they're not familiar with interrupt-level programming, it'll be a gentle reminder that there be dragons here; the sensible ones will familiarise themselves with the concepts in low-level programming. If they are familiar with the concepts already, it'll be a reminder that semantics include the possibility of reentrancy and that they should code accordingly conservatively.

Middleware (solidity, web3.js) can go its own way obviously, but at least this sets the standard.

On that note, I'd like to see middleware adopt a five-way model here:

- `this.<function>(dest, params)`: Uses the new `STATIC_CALL` (`CONST_CALL`?). No state changes may happen as a result of this. Reentrant-safe.
- `this.send(dest, params)`: Sends funds providing a bare minimum of gas. No re-entrancy possible.
- `this.post(dest, params)`: Like send, except that further state transitions in the current execution are moved to precede it. It's non-trivial to get right, but basically, you'd buffer up all the operands (including the pointed-to memory if necessary). Always "succeeds". Reentrancy-safe.
- `this.post_or_throw(dest, params)`: Same as `post`, except would throw if `CALL` fails. Reentrancy-safe.
- `this.interrupt(dest, params)`: DANGEROUS: defaults to using all gas, returns something, executes immediately. UNSAFE. Just like what happens currently.