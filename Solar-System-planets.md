Solar System planets are designed with the `Planet` model.

## Planet

### `#name` (`String`)

Name of the planet.

### `#date_of_discovery` (`String`)

Date of planet's discovery. Some are mentioned as `"Unknown"` because planets like Venus or Mars are known for thousands of years. This field has to be a `String`.

### `#discovered_by` (`String`)

People who discovered the planet. Might be `"Known by the Ancients"` for the same reasons as `#date_of_discovery`.

### `#orbit_size` (`Integer`)

Orbit size around the Sun, in km.

### `#mean_orbit_velocity` (`Float`)

Mean orbital speed around the Sun, in m/s.

### `#orbit_eccentricity` (`Float`)

Orbital eccentricity, determines the amount by which its orbit around another body deviates from a perfect circle.

### `#equatorial_inclination` (`Float`)

Angle between equatorial plane and orbital plane, in degree.

### `#equatorial_radius` (`Float`)

Distance from the planet's center to the equator, in km.

### `#equatorial_circumference` (`Float`)

Circumference at the equator, in km.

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

### `#minimum_surface_temperature` (`Integer`)

Minimum temperature at the surface, in K. If equals `#maximum_surface_temperature`, the gap is not available.

### `#maximum_surface_temperature` (`Integer`)

Maximum temperature at the surface, in K. If equals `#minimum_surface_temperature`, the gap is not available.
