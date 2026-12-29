# Christmas v. Easter

![Oblique equirectangular world map](https://repository-images.githubusercontent.com/1516092846/f04239fc-f45b-4d60-913a-ff643f4226c2)

This is a simple single-page HTML+ES6 app that renders a world map showing
which places on Earth are closer to Christmas Island than to Easter Island,
along with a layman’s write-up of how the map was conceived.

► [View the map and write-up](https://seav.github.io/christmas-v-easter/)

## Cartography development

### Constructing the two zones

The map compares great-circle distances to the two islands. To massively
simplify the math, each island is treated as a single point at roughly its
centroid, instead of measuring to its coastline. The Earth is also treated as a
sphere rather than an ellipsoid.

I estimate that the errors from these two simplifications are barely visible
at the scale that the map is drawn.

For GIS practitioners, the centroid simplification means that the problem
reduces to a [Voronoi tessellation](https://en.wikipedia.org/wiki/Voronoi_diagram)
of the Earth’s surface with two points. Furthermore, the spherical
simplification means that the border between the two regions is just the great
circle equidistant from the two points, so the two zones are perfect
hemispheres.

Fortunately, [D3](https://d3js.org), the mapping library I use to render the
map, already provides the functions for constructing these hemispheres. First,
`geoDistance()` gives us the distance between the two islands in radians.
Second, `geoInterpolate()` gives us a function for selecting points along the
great circle connecting the two islands.

We use these two functions to find the coordinates of the centers of the two
hemispheres. Given the distance $d$ between the islands in radians, inputting
$\frac{1}{2}\pm\frac{\pi/2}{d}$ to the interpolation function gives us those
hemisphere centers.

To explain, the interpolation function takes a number as input and returns a
position, such that $0$ gives the first island and $1$ the second. In those
input units, the quantity $\frac{\pi/2}{d}$ is equivalent to 90°. So
$\frac{1}{2}$ (the midpoint) plus or minus that quarter turn gives us the
hemisphere centers.

Finally, D3 also gives us another handy function, `geoCircle()`, for getting
circles on a sphere. Providing it with one of the hemisphere centers and a
radius of 90° gives us the desired hemisphere.

### Map crafting

For the oblique map, we want three properties:

1. the great circle connecting the islands has to lie exactly on the map’s
   horizontal center line,
2. the two hemispheres have to render as perfect squares, and
3. those squares should cover exactly the two halves of the map.

We get this by calling the D3 projection’s `rotate()` method with the correct
parameters, [$\lambda$, $\phi$, $\gamma$].

The first two parameters, $\lambda$ and $\phi$, are the negated coordinates of
either the islands’ midpoint or its antipode. This places that point at the
exact center of the map.

The third parameter, $\gamma$, is one of the two directions normal to the great
circle at the selected center point. To find it, we define a `bearing()`
function, which implements the standard spherical trigonometric formula for
computing $\theta$, the bearing (aka forward azimuth) from one location on the
sphere, ($\lambda_1$, $\phi_1$), to another, ($\lambda_2$, $\phi_2$):

$$
\theta = \operatorname{atan2}\bigl(
  \sin\Delta\lambda \cos\phi_2,\;
  \cos\phi_1 \sin\phi_2 - \sin\phi_1 \cos\phi_2 \cos\Delta\lambda
\bigr),
$$

where

$$\Delta\lambda = \lambda_2 - \lambda_1$$

Selecting either the midpoint or antipode then puts the part of the great
circle near either the antimeridian or the prime meridian around the map’s
center. Then selecting one or the other of the two normal directions gives
maps rotated by 180° relative to each other.

For my map, I selected the antipode and the “negative” normal to get the
arrangement and orientation I wanted: the North Pole near the top and the prime
meridian near the middle.

## Running locally

The project is just a static HTML page with no build step. Just serve the
directory using a local HTTP server. For example, you can use Python and run
the following shell command from the directory with the HTML file:

``` bash
python3 -m http.server 8000
```

With the command above, open http://localhost:8000/. An internet connection is
needed to load third-party JavaScript libraries, geodata, fonts, and flag
images.

## Resources and dependencies

* 1:50m [Natural Earth](https://www.naturalearthdata.com) countries vector dataset (public domain)
* [Chile flag image](https://commons.wikimedia.org/wiki/File:Nuvola_Chile_flag.svg) from [WikiProject Nuvola 2.0+](https://commons.wikimedia.org/wiki/Commons:WikiProject_Nuvola_2.0%2B) (public domain)
* [Australia flag image](https://commons.wikimedia.org/wiki/File:Nuvola_Australian_flag.svg) from WikiProject Nuvola 2.0+ ([GNU Lesser General Public License v3](https://www.gnu.org/licenses/lgpl-3.0.html))
* [Mohave font via Google Fonts](https://fonts.google.com/specimen/Mohave) ([SIL Open Font License v1.1](https://openfontlicense.org/open-font-license-official-text/))
* [Roboto font via Google Fonts](https://fonts.google.com/specimen/Roboto) (SIL Open Font License v1.1)
* [D3](https://d3js.org) for map rendering and the equirectangular projection ([ISC license](https://github.com/d3/d3/blob/main/LICENSE))
* [d3-geo-projection](https://github.com/d3/d3-geo-projection) for the Robinson projection ([ISC license](https://github.com/d3/d3-geo-projection/blob/main/LICENSE))

## License

 Licensed under the [MIT License](https://github.com/seav/christmas-v-easter/blob/main/LICENSE).

 See the linked resources above for their respective licenses.
