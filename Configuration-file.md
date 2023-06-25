Levels are defined using a configuration file, with the following format

There are two sections to the configuration file

1. LEVEL - General level settings are defined here
2. BRICKS - Within this section, there is a row for each line of bricks

The number of bricks on each row can be different and the code will render the bricks accordingly.

The format of the RowX lines are a comma separated list of bricks with the numbers representing the number of collisions required to disintegrate the brick. Each entry in a RowX line can also have a colon and a number, which represents the number of collisions and the power value attributed to this brick e.g. -1:1 represents an indestructible brick, with a power value that will give any balls on the screen fireball power.

```
[LEVEL]
number = 1
name = Easy peasy
difficulty = Easy
audio = sounds/powerful-beat-121791.mp3
background = images/jeremy-thomas-E0AHdsENmDg-unsplash.jpg
powertime = 10
countdown = 90
lives = 5

[BRICKS]
row1 = 1,1,1,1,1,1,1,1,1,1
row2 = 1,2,1,1,1,1,1,1,1,4
row3 = 1,1,3,1,1,1,1,1,1,4
row4 = 3,1,1,4,1,1,1,1,1,3
row5 = 4:1
row6 = 2:4
```