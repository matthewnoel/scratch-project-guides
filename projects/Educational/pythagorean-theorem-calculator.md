# Pythagorean Theorem Calculator 📐

## Find a shortcut

Imagine walking 3 steps east and then 4 steps north. How many steps would it take to walk straight from your starting point to the same finish line?

Draw the two paths on graph paper. They form a right triangle. The two sides that meet at the right angle are called **legs**. The side opposite the right angle is the **hypotenuse**. That's our shortcut!

## Ask for the two leg lengths

Create three variables called `LegA`, `LegB` and `SumOfSquares`. Ask for each length in the same unit. Save the first answer before you ask the next question because Scratch replaces `answer` each time.

```scratchblocks
when green flag clicked
ask [How long is the first leg?] and wait
set [LegA v] to (answer)
ask [How long is the second leg?] and wait
set [LegB v] to (answer)
```

## Calculate the shortcut

The Pythagorean theorem says that if we square each leg length and add the results, we get the square of the hypotenuse. To square a number, multiply it by itself.

Add this block below your script. For our walk, `3 × 3 + 4 × 4 = 25`.

```scratchblocks
set [SumOfSquares v] to (((LegA) * (LegA)) + ((LegB) * (LegB)))
```

What number multiplied by itself gives us 25? That's the square root of 25. In **Operators**, find the `abs of` block and choose `sqrt` from its menu. Put it inside a `say` block.

```scratchblocks
say ([sqrt v] of (SumOfSquares))
```

Click the green flag and enter `3` and `4`. Your sprite should say `5`. That's two steps shorter than walking all seven steps around the corner!

## Going Further 🚀

- Try `5` and `12`. Does your sprite say `13`?
- Swap the lengths. Why does the answer stay the same?
- Try `1` and `1`. Can you explain the decimal answer by drawing the diagonal of a square?
