# 07: Sequential compressor start

**Shows:** two chained on-delay timers (TON) that start three compressors one after another, with Stop and any overload dropping the whole sequence.

## Brief

Three compressors on one run command.

- Start latches the run command. Compressor 1 starts at once.
- Compressor 2 starts 4 seconds after compressor 1, and compressor 3 starts 4 seconds after compressor 2.
- Stop turns everything off at once and resets the timers.
- If any compressor's overload trips, all three stop.
- Clearing the overload must not restart anything. The operator has to press Start again.

## I/O list

| Tag | Type | Address | Description |
|---|---|---|---|
| Start_PB | Input | %IX6.0 | Start button, TRUE when pressed |
| Stop_PB | Input | %IX6.1 | Stop button, TRUE when pressed |
| Comp1_Overload | Input | %IX6.2 | Compressor 1 overload, TRUE when tripped |
| Comp2_Overload | Input | %IX6.3 | Compressor 2 overload, TRUE when tripped |
| Comp3_Overload | Input | %IX6.4 | Compressor 3 overload, TRUE when tripped |
| System_Run | Memory | none | Run command for all three compressors. Latched on by Start_PB, dropped by Stop_PB or any compressor overload |
| Comp1_Run | Output | %QX6.0 | Output to compressor 1 contactor. TRUE runs the compressor. On while System_Run is on |
| Comp2_Run | Output | %QX6.1 | Output to compressor 2 contactor. TRUE runs the compressor. Comes on 4 seconds after compressor 1 (via Comp2_Delay), off when compressor 1 stops |
| Comp3_Run | Output | %QX6.2 | Output to compressor 3 contactor. TRUE runs the compressor. Comes on 4 seconds after compressor 2 (via Comp3_Delay), off when compressor 2 stops |
| Comp2_Delay | Timer (TON) | none | 4 second start delay for compressor 2. Times while compressor 1 runs, resets when it stops |
| Comp3_Delay | Timer (TON) | none | 4 second start delay for compressor 3. Times while compressor 2 runs, resets when it stops |

## Ladder

![Ladder diagram in OpenPLC Editor](ladder.png)

Rung comments:

1. Run command latches on with Start. Stop or any compressor overload drops it, so nothing restarts until Start is pressed again.
2. Compressor 1 starts as soon as the run command is on. Any compressor overload stops it.
3. Compressor 2 starts 4 seconds after compressor 1. It stops when compressor 1 stops, which also resets the timer.
4. Compressor 3 starts 4 seconds after compressor 2 (8 seconds after Start). It stops when compressor 2 stops.

## Design notes

- **The overloads sit outside the seal-in branch.** All three normally closed overload contacts are in series with Stop_PB, after the Start/System_Run branch. A trip breaks the whole rung, so System_Run drops and stays off. If an overload were inside the Start branch, the seal-in would bypass it, and all three compressors would restart by themselves the moment the overload cleared. Test 6 proves they don't.
- **Each timer is fed by the compressor before it.** When compressor 1 stops, for any reason, Comp2_Delay's input goes FALSE and resets. Compressor 2 drops, which resets Comp3_Delay, and compressor 3 drops after it. Stopping always resets the sequence, so a restart always takes the full 4 + 4 seconds.
- **The brief only asked for compressor 1's overload to stop the set.** Here any of the three overloads does, because one tripped compressor should stop the sequence it belongs to.

## Test record

Tested in the OpenPLC simulator.

| # | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start | Compressor 1 at once, compressor 2 at 4 seconds, compressor 3 at 8 seconds | Pass |
| 2 | Press Stop while all three are running | All three off at once, timers reset | Pass |
| 3 | Comp1_Overload TRUE while all three are running | All three stop | Pass |
| 4 | Comp2_Overload TRUE while all three are running | All three stop | Pass |
| 5 | Comp3_Overload TRUE while all three are running | All three stop | Pass |
| 6 | Clear the overload after a trip | Nothing restarts until Start is pressed | Pass |
