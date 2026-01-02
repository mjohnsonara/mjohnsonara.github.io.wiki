# Draw Grid

Takes a polyline file with a baseline and generates an ARA style grid layer with 1m and 5m lines labeled with the grid.

|Display Name|Data Type|Default |Notes |
|----|----|----|----|
|Grid|Layer| |A polyline layer containing a baseline that will be used to draw the grid |
|Test Units|Layer| |A polygon layer that will recieve the test units, must have `unitype[short]` and `unitname[string]` fields |
|Grid Height| Double | 0 | How many metres lines to create north (To the left) of the baseline default 0 which will create a square (equal to the number on the baseline)|
|X Start| Double | 100 | Used as the start of the x axis|
|Y Start| Double | 200 | Used as the start of the y axis|