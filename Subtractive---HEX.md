The trouble with a color’s name is that it never really is perceived as the exact same color to two different individuals — especially if they have a stake in a website’s emotional impact. Name a color, and you’re most likely to give a misleading impression. Even something like “blue” is uncertain. To be more precise, it could be “sky blue”, “ocean blue”, “jeans blue” or even “arc welder blue”.

Descriptions vary with personal taste and in context with other colors. We label them “indigo”, “jade”, “olive”, “tangerine”, “scarlet” or “cabaret”. What exactly is “electric lime”? Names and precise shades vary — unless you’re a computer.

## Breaking Hexadecimal Into Manageable Bytes

Pixels on back-lit screens are dark until lit by combinations of red, green, and blue. Hex numbers represent these combinations with a concise code. That code is easily broken. To make sense of #970515, we need to look at its structure:

The first character # declares that this “is a hex number.” The other six are really three sets of pairs that could be either: 0–9 or a–f. This seems to be in order to restrict the Hex (# -- | -- | --) numbers to the smallest denomination possible. Later than nine would add an additional number (#__ __|__ __|__ __|) which is much worse. Each pair then controls one primary additive color. Red, Green and Blue. The higher the numbers are, the brighter each primary color is. 

Each pair can only hold two characters, but #999999 is only medium gray. To reach colors brighter than 99 with only two characters, each of the hex numbers use letters to represent the numbers over 9: What would be the 10–16 range. A, B, C, D, E, and F after 0–9 makes an even 16, not unlike jacks, queens, kings and aces in cards. 

Being mathematical, computer-friendly codes, hex numbers are strings full of patterns. For example, because 00 is a lack of primary and ff is the primary at full strength, 

    #000000 is black (no primaries) 
    #ffffff is white (all primaries)

 We can build on these to find additive and subtractive colors. Starting with black, change each pair to ff:

    #000000 is black, the starting point.  
    #**ff**0000 stands for the brightest red.
    #00**ff**00 stands for the brightest green.
    #0000**ff** stands for the brightest blue.

Subtractive colors start with white, i.e. with the help of #ffffff. To find subtractive primaries, change each pair to 00:

    #ffffff is white, the starting point. 
    #**00**ffff stands for the brightest cyan.
    #ff**00**ff stands for the brightest magenta.
    #ffff**00** stands for the brightest yellow.

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/HEX.png"
alt="drawing" height="300px" width="80%" align="center" />


Mixing additive colors to make subtractives

## Shortcut in Hex 

Hex numbers that use only three characters, such as #fae, imply that each ones place should match the sixteens place. Thus #fae expands to #ffaaee and #09b really means #0099bb. These shorthand codes provides brevity in code.

In most cases, one can read a hex number by ignoring every other character, because the difference between the sixteens place tells us more than the ones place. That is, it’s hard to see the difference between 41 and 42; easier to gauge is the difference between 41 and 51.

## React Data Grid

A React Data Grid that makes a developer’s life easier? Yes, there is one: the KendoReact Grid
GET A DATA GRID!
Diagram emphasizing the first character in each pair of characters

The example above has enough difference among its sixteens place to make the color easy to guess — lots of red, some blue, no green. This would provide us with a warm violet color. Tens in the second example (9, 9 and 8) are very similar. To judge this color, we need to examine the ones (7, 0, and 5). The closer a hex color’s sixteens places are, the more neutral (i.e. less saturated) it will be.

Understanding hex colors lets designers do more than impress co-workers and clients by saying, “Ah, good shade of burgundy there.” Hex colors let designers tweak colors on the fly to improve legibility, identify elements by color in stylesheets, and develop color schemes in ways most image editors can’t.

## Keep Shades in Character

To brighten or darken a color, one’s inclination is often to adjust its brightness. This makes a color run the gamut from murky to brilliant, but loses its character on either end of the scale. For example, below a middle green becomes decidedly black when reduced to 20% brightness. Raised to 100%, the once-neutral green gains vibrancy.

A funny thing happens when we treat hex colors as if they were increments of ten. By adding one to each of the left-hand character of each pair, we raise a color’s brightness while lowering its saturation. This prevents shades of a given color from wandering too closely to pitch black or brilliant neon. Altering hex pairs retains the essence of a color.

Diagram showing how hex affects brightness and saturation. 

* #203000 (base green tone)
* #300020 (base red tone)
* #002030 (base blue tone)

<br>

|       | HEX  | HEX  | HEX  | HEX  | HEX  | HEX  | HEX  | HEX  | HEX  | HEX  |
| -----:|:----:| ----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|
| RED   |  20  |  30  |  40  |  50  |  60  |  70  |  80  |  90  |  a0  |  b0  |
| GREEN |  30  |  40  |  50  |  60  |  70  |  80  |  90  |  a0  |  b0  |  c0  |
| BLUE  |  00  |  10  |  20  |  30  |  40  |  50  |  60  |  70  |  80  |  90  |

<br>

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/shaders/red.png"
alt="drawing" height="300px" width="31%" align="left" />

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/shaders/blue.png"
alt="drawing" height="300px" width="31%" align="left" />

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/shaders/green.png"
alt="drawing" height="300px" width="31%" align="left" />

