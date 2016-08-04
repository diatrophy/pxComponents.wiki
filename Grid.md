A Grid can be described as a matrix of uniform sized sectors. Only sectors above and below are visible in the viewport. Cells within a grid can span multiple sectors horizontally. The viewport remains stationary, while the grid is moved. In the current implementation, the grid starts off with 6 sectors, and grows as the user navigates the menu.

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/grid/sectors.png)

# Grid Neighbor Search

In each sector, a cell is aware of its neighbor. The left/right relationship is easily established by storing the cells in an ordered array. The top/bottom relationship is established by assigning each cell to a bucket, and then correlating theses buckets across rows (as shown in the diagram below).

In the example below both **Action News** and **NBC News** are assigned to Bucket 1, and therefore they know about each other.

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/grid/neigborSearch.png)

Across sectors, the same pattern above is employed, but we need run the algorithm over adjoining rows and columns.

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/grid/neigborSearch2.png)

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/grid/neigborSearchAcrossSectors.png)

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/grid/neigborSearchAcrossSectors2.png)

# Sector loading

At any time there should only be 5 sectors loaded in memory - the current sector, top, bottom, left and right. As the user navigates to a new sector, adjoining sectors are loaded dynamically.

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/grid/sectorLoading.png)

# Time Line

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/grid/timeLine.png)

