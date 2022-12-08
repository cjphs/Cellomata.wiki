## States
States are defined at the very beginning of the script. The first state becomes the grid's default, i.e. whenever the grid is reset, it gets filled with whatever you put down as the first state.

### Examples

```
state0, state1, state2
@colors
red, green, blue
```

Example for John Conway's Game of Life:

```
dead, alive
@colors
black, white
```

## Transitions

### Examples:
Suppose we already defined some states called state0, state1, state2. State0 becomes State1 if there are other state1 cells nearby. If there are no state1 cells nearby, and if there are state2 cells nearby, state

```
state0 becomes:
state1 if state1 nearby
state2 if state2 nearby
state0 otherwise.
```