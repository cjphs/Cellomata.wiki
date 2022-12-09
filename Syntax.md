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

## Rules

Each cell state can have rules associated with it. These define what happens to the cell in the next iteration of the automaton. Here's an example of how a rule may be defined:

```
Dead becomes:
Alive if 3*Alive nearby
Dead otherwise.
```

### Locality arguments
- `nearby` - 
- Directional:
-- `left`, `right` to check the cells to the left and right of the current cell respectively
-- `above`, `below` etc