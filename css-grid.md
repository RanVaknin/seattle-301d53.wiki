To initiate the grid capabilities of CSS we have to target the container we wish to apply the grid rules "on" by doing the following:

container {
display:grid,
}

rows and columns.
If we wish to display the contents of parent element in rows we can write the following:

grid-template-rows:
or
grid-template-columns:

sizing element within grid container:
if container has 4 elements we can write the following:
grid-template-rows: 1fr 1fr 2fr,
elements 1,2,3 will get the sizes 1fr, 1fr and 2fr respectively. the last element will be as big as its content.





