# CSS Grid Layout

Grid Layout- A CSS layout mode that divides a webpage into a rectangular grid in which to position page elements. Unlike Flexbox, this is a two-dimensional layout.

Grid Container- Any element that has the CSS property display set to grid to create a block-level grid container or inline-grid. 
Ex: <div style="display: grid;"></div>

Grid Item- A child element of a grid container that is by default placed into a single grid cell.

grid-template-columns- This is the property that defines the grid container's number of columns and optionally the width of each column.
Ex: grid-template-columns: 50px 90px auto auto;
- 4 column grid, 1st 50px wide, 2nd 90px wide, 2rd & 4th columns split evenly across whatever space is left.

# Controling the Grid Container

Gap- Find the gap between each grid row and column.
Ex: gap: 5px 25px

grid-template-rows- Defines the height of each row.
Ex: grid-template-rows: 20px 40px; 1st row 20px. 2nd row 40px.

justify-content- Horizontally aligns grid items inside the grid container using values: start, end, center, stretch, space-around, space-between, space-evenly

align-content- Vertically aligns grid items inside the grid container using values: start, end, center, stretch, space-around, space-between, space-evenly


grid-row - Lists the grid item's starting and ending row line numbers.
Ex: grid-row: 1 / 3;

grid-column- Lists the grid item's starting and ending column line numbers.
Ex: grid-column 1 / 2;

grid-area- Lists the grid item's starting and ending row and column numbers.
Ex: grid-area: 2 / 3 / 4;

# Naming Grid items (sections)

grid-area (concept)- Names sections of the grid and allows you to assign elements to certain secitons.

grid-template-area- Specifies the grid layout using the named grid items.

