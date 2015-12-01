Solar System planets are designed with the `Planet` model.

## Planet

### `#name` (`String`)

Name of the planet.

### `#date_of_discovery` (`String`)

Date of planet's discovery. Some are mentioned as `"Unknown"` because planets like Venus or Mars are known for thousands of years. This field has to be a `String`.

### `#discovered_by` (`String`)

People who discovered the planet. Might be `"Known by the Ancients"` for the same reasons as `#date_of_discovery`.

### `#mean_orbit_size` (`Integer`)

Mean orbit size around the Sun, in km.

### `#semimajor_axis` (`Integer`)

Longest diameter of the orbit, in km.

### `#perihelion` (`Integer`)

Point in the orbit of the planet where it is nearest to the Sun, in km.

### `#aphelion` (`Integer`)

Point in the orbit of the planet where it is farthest to the Sun, in km.

### `#sidereal_orbital_period` (`Float`)

Time required for one complete revolution of the planet about the sun, in days.

### `#tropical_orbital_period` (`Float`)

Time that elapses between two alignments of the planet's axis of rotation with the Sun, in days.

### `#mean_orbital_velocity` (`Float`)

Mean orbital speed around the Sun, in m/s.

### `#maximum_orbital_velocity` (`Float`)

Maximal orbital speed around the Sun, in m/s.

### `#minimum_orbital_velocity` (`Float`)

Minimal orbital speed around the Sun, in m/s.

### `#orbital_eccentricity` (`Float`)

Orbital eccentricity, determines the amount by which its orbit around another body deviates from a perfect circle.

### `#equatorial_inclination` (`Float`)

Angle between equatorial plane and orbital plane, in degree.

### `#orbital_inclination` (`Float`)

Angle between the plane of the orbit of the planet and the ecliptic, in degree.

### `#equatorial_radius` (`Float`)

Distance from the planet's center to the equator, in km.

### `#equatorial_circumference` (`Float`)

Circumference at the equator, in km.

### `#polar_radius` (`Float`)

Distance from the planet's center to the North and South Poles, in km.

### `#volumetric_mean_radius` (`Float`)

Radius of the planet of volume equal to the ellipsoid, in km.

### `#ellipticity` (`Float`)

Compression of the planet along a diameter to form an ellipse.

### `#volume` (`Decimal`)

How much three-dimensional space the planet occupies, in km³.

### `#mass` (`Decimal`)

Mass, in kg.

### `#density` (`Float`)

Ratio of the mass of the planet to the volume of space it takes up, in g/cm³.

### `#surface_area` (`Integer`)

Surface area, in km².

### `#surface_gravity` (`Float`)

Gravitational acceleration experienced at the planet's surface, in m/s².

### `#escape_velocity` (`Integer`)

Speed an object needs to be travelling to break free of the planet, m/s.

### `#sidereal_rotation_period` (`Float`)

Time it takes to complete one revolution around its axis of rotation relative to the Sun, in hours.

### `#length_of_day` (`Float`)

Planet's solar day, in hours.

### `#acceleration` (`Float`)

Surface acceleration, in m/s².

### `#standard_gravitational_parameter` (`Float`)

Product of the gravitational constant and the planet's mass, in km³/s².

### `#bond_albedo` (`Float`)

Fraction of power in the total electromagnetic radiation incident on the planet that is scattered back out into space.

### `#visual_geometric_albedo` (`Float`)

Ratio of the planet's actual brightness as seen from the light source.

### `#visual_magnitude` (`Float`)

Measure of the planet's brightness as seen by an observer on Earth.

### `#solar_irradiance` (`Float`)

Power per unit area produced by the Sun in the form of electromagnetic radiation, in W/m².

### `#black_body_temperature` (`Float`)

Temperature of a black body that would emit the same total amount of electromagnetic radiation, in K.

### `#minimum_surface_temperature` (`Integer`)

Minimum temperature at the surface, in K. If equals `#maximum_surface_temperature`, the gap is not available.

### `#maximum_surface_temperature` (`Integer`)

Maximum temperature at the surface, in K. If equals `#minimum_surface_temperature`, the gap is not available.
