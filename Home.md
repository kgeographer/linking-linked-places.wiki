<img src="http://dh.stanford.edu/topotime/images/example01.png" alt="Lifespans of 50 US states and related periods">

**Topotime** is a data model, a D3 layout for interactive timelines, and some Python utility programs for representing historical time periods of all kinds (events, named periods, lifespans, etc.) and calculating relations between them. Topotime handles several vague qualifiers, including **_before_**, **_after_**, **_about_**, and **_sometime during_**. Topotime timespans (_tSpan_) can also refer to other tSpans in a _PeriodCollection_. 

The principle data format for representing a Topotime PeriodCollection is JSON (soon to be JSON-LD), although the D3 layout will parse an abbreviated .CSV format as well. The Topotime Python programs will parse the same JSON data and generate 2D geometries which can be computed over with the <a href="https://pypi.python.org/pypi/Shapely" target="_blank">Shapely Python library</a>.

<img src="http://dh.stanford.edu/topotime/images/geom_ww2.png" alt="Spatial representation of 8 events with varying uncertainty">

This is very much work-in-progress, and contributions of ideas and coding are most welcome.

* [Topotime v 0.1 specification](wiki/Topotime-v-0.1-specification)
* [Preliminary ontology patterns](wiki/Topotime-v-0.1-ontology-patterns)