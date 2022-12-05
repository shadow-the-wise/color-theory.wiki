The RGB color model is an [additive](https://en.wikipedia.org/wiki/Additive_color) [color model](https://en.wikipedia.org/wiki/Color_model) in which the [red](https://en.wikipedia.org/wiki/Red), [green](https://en.wikipedia.org/wiki/Green) and [blue](https://en.wikipedia.org/wiki/Blue) [primary colors](https://en.wikipedia.org/wiki/Primary_color) of light are added together in various ways to reproduce a broad array of [colors](https://en.wikipedia.org/wiki/Color). The name of the model comes from the initials of the three [additive primary colors](https://en.wikipedia.org/wiki/Additive_primary_colors).

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/red.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; red

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/green.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; green

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/blue.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; blue

RGB refers to a system for representing the colors to be used on a computer display. Red, green, and blue can be combined in various proportions to obtain any color in the visible spectrum. Levels of R, G, and B can each range from 0 to 100 percent of full intensity. Each level is represented by the range of decimal numbers from 0 to 255 (256 levels for each color). This is a spectrum of color from white to black and equivalent to the range of: 

    binary numbers from 00000000 to 11111111 
    hexadecimal 00 to FF

    black - Red=0,   Green=0,   and Blue=0
    White - Red=255, Grenn=255, and Blue=255

The total number of available colors is 

    256 x 256 x 256 =  16,777,216

The format of the RGB nomenclature is: 

    RGB(255,255,255)

The first block represent the red level, the second the green level and the last digits represent the blue level. 

In order to actually display the colors for all possible values, the computer display system must have 24 bits to describe the color in each [pixel](https://www.techtarget.com/whatis/definition/pixel). In display systems or modes that have fewer bits for displaying colors, an approximation of the specified color will be displayed.


## Additive colors

To form a color with RGB, three light beams must be superimposed (for example by emission from a black screen or by reflection from a white screen). Each of the three beams is called a component of that color, and each of them can have an arbitrary intensity, from fully off to fully on, in the mixture.

The RGB color model is additive in the sense that the three light beams are added together, and their light spectra add, wavelength for wavelength, to make the final color spectrum. 

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/RGB.png"
alt="drawing" height="250px" width="30%" align="center" /> &nbsp; &nbsp; 

This is essentially opposite to the subtractive color model, particularly the CMY color model, that applies to paints, inks, dyes, and other substances whose color depends on reflecting the light under which we see them.

## Primary Color

When one of the components has the strongest intensity, the color is a hue near this primary color 

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/red.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; red-ish

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/green.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; green-ish

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/blue.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; blue-ish

A secondary color is formed by the sum of two primary colors of equal intensity:

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/cyan.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; cyan - (blue and green)

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/magenta.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; magenta - (blue and red)

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/yellow.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; yellow - (green and red)

Every secondary color is the complement of one primary color on the color wheel:

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/cyan.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; complements &nbsp; &nbsp;<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/red.png"
alt="drawing" height="24px" width="24px" align="center" />

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/magenta.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; complements &nbsp; &nbsp;<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/green.png"
alt="drawing" height="24px" width="24px" align="center" /> 

<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/yellow.png"
alt="drawing" height="24px" width="24px" align="center" /> &nbsp; &nbsp; complements &nbsp; &nbsp;<img
src="https://github.com/shadow-the-wise/color-theory/blob/master/images/24x24/blue.png"
alt="drawing" height="24px" width="24px" align="center" /> 

The RGB [color model](https://en.wikipedia.org/wiki/Color_model) itself does not define what is meant by red, green, and blue colorimetrically, and so the results of mixing them are not specified as absolute, but relative to the primary colors. When the exact [chromaticities](https://en.wikipedia.org/wiki/Chromaticity) of the red, green, and blue primaries are defined, the color model then becomes an [absolute color space](https://en.wikipedia.org/wiki/Absolute_color_space), such as [sRGB](https://en.wikipedia.org/wiki/SRGB) or [Adobe RGB](https://en.wikipedia.org/wiki/Adobe_RGB_color_space); see [RGB color space](https://en.wikipedia.org/wiki/RGB_color_space) for more details.

## Web Based

In creating Web pages, the number of RGB values that are recommended for use is considerably reduced - first, by the fact that many displays can handle only 256 colors and, secondly, because PC and Mac Web browsers handle 40 of these 256 colors slightly differently. In order to ensure that your colors will be consistent on both browsers, a palette of the 216 colors common to both PC and Web browsers is recommended. Any color outside of these will be dithering (approximated).

## Devise Dependent

RGB is a device-dependent color model: different devices detect or reproduce a given RGB value differently, since the color elements (such as [phosphors](https://en.wikipedia.org/wiki/Phosphor) or [dyes](https://en.wikipedia.org/wiki/Dye)) and their response to the individual red, green, and blue levels vary from manufacturer to manufacturer, or even in the same device over time. Thus an RGB value does not define the same color across devices without some kind of [color management](https://en.wikipedia.org/wiki/Color_management). Color management helps to achieve the same appearance on all of these devices, provided the devices are capable of delivering the needed color intensities.


