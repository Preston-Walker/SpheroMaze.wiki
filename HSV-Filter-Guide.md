# HSV Filter Guide
The camera filter setting pulls up a window with 6 sliders. The first two are for hue min and max, the next two are for saturation min and max, and the final two are for value min and max. First set the sliders to make the walls appear and everything else disappear, then repeat for the endpoint, and finally the Sphero ball.

## Hue
The Hue values are the main thing that will be different between the walls, endpoint, and Sphero. The approximate colors are listed below, it is possible that you will need to go outside of that range though. The endpoint in particular could be challenging because it can sometimes fall into the magenta category and sometimes the red category. Because red is the point at which the scale wraps around, including both categories would include all colors in the spectrum. You will likely need to either include red or magenta based on where most of the square is included.

Angle | Color
-- | --
0-60 | Red
60-120 | Yellow
120-180 | Green
180-240 | Cyan
240-300 | Blue
300-360 | Magenta

## Saturation
Saturation is fairly straightforward. The lower the saturation, the closer you are to a grayscale color. All of our components have a relatively high saturation, so you will want the max slider to be near the top.

## Value
The value parameter can be thought of as how much light there is. A value of zero would be like looking at something in pure darkness, regardless of the color, it will appear black. Likewise, a high value will be like seeing something in a well-lit environment. The presence of a lot of light won't make all colors appear to be white, the colors will be vibrant. This will likely be the parameter that changes most when operating the maze in different enviornments.

![HSV-color-space-Hue-saturation-value](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/685bfb3f-6067-4696-95d8-3eaca72384e3)





