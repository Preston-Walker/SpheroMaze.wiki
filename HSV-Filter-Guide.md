# HSV Filter Guide
The camera filter setting pulls up a window with 6 sliders. The first two are for hue min and max, the next two are for saturation min and max, and the final two are for value min and max.

## Hue
The Hue values are the main thing that will change between the walls, endpoint, and Sphero. The approximate colors are listed below, it is possible that you will need to go outside of that range though. The endpoint in particular could be challenging because it can sometimes fall into the magenta category and sometimes the red category. Because red is the point at which the scale wraps around, including both categories would include all colors in the spectrum. You will likely need to either include red or magenta based on where most of the square is included.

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
The value parameter

![HSV-color-space-Hue-saturation-value](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/685bfb3f-6067-4696-95d8-3eaca72384e3)





