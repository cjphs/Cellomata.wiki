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

### Probabilities

## Variables
For locality counts & probabilities, variables can be used instead.

For example, if we have states [Zero, A, B, C], and we want a cell with the state Zero to have the state of which there are at least 5 instances around the cell, we write: 
```
Zero becomes:
One if >4*One nearby
Two if >4*Two nearby
Three if >4*Three nearby
Zero otherwise.
```

can be simplified into:
```
x = 4

Zero becomes:
One if >t*One nearby
Two if >t*Two nearby
Three if >t*Three nearby
Zero otherwise.
```

Similarly for probabilities:

```
p = 0.25

Zero becomes:
One with chance p 
Two with chance p
Three with chance p
Four otherwise.

# Zero becomes any of the other states with chance 1/4.
```

## Simulator arguments
`@width <integer>` number of cells along the grid's width  
`@height <integer>` number of cells along the grid's height

`@wrap <true/false>` whether or not the grid wraps around itself (i.e. cells along the right edge interact with cells on the left edge)   
`@colors <color for state 1>, <color for state 2>, <color for state 3>, ...`  