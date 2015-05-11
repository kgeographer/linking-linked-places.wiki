Topotime is a data model, pragmatic JSON data format, D3 timeline layout, and functions for representing and computing over complex spatial-temporal phenomena, particularly for historical applications. Whereas Topotime v0.1 was focused on time, Topotime v0.2 models the spatial and temporal attributes of geographic features co-equally, and adopts the basic form of GeoJSON-LD.

##GeoJSON Compatibility
GeoJSON (and close cousin TopoJSON) are arguably the most commonly used formats for web mapping applications. It is therefore desirable that a new data model and format joining spatial and temporal attributes for geographic features do so by extending GeoJSON. A goal of this project is that any existing GeoJSON-compatible software be able to interpret a Topotime data file as GeoJSON, with extended elements simply ignored.

Topotime-compatible software would offer a range of functionality for rendering web maps and timelines, and computing over temporal expressions. Topotime v0.1 has some D3 JavaScript and Python code that works with the earlier format. Updating those to fit the new model is the work before us.

##Basics
This project tries to accommodate the fact that many geographic features are "event-like" (e.g. crimes, tweets, journeys, trajectories) or otherwise inherently temporal (e.g. political boundaries, flows of anything over an interval). In fact **__all__** geographic features have temporal attributes, whether or not we have that data or use them for a particular application. Likewise, many temporal things are inherently spatial (e.g. historical periods like _Bronze Age Britain_; see [the PeriodO project](http//perio.do), [Pleiades Period Vocabulary](http://pleiades.stoa.org/vocabularies/time-periods)). All events occur somewhere, with a spatial footprint we might like to map.

Like GeoJSON and GeoJSON-LD, Topotime represents collections of geographic features in a **FeatureCollection**. It differs from those formats in a few important respects:

* A **Feature** can be either an essentially spatial thing (a place) or temporal thing (a period or event of any complexity).  
* All **Feature**s have a default **geometry**, zero or more default **properties**, and optional default **when** object.
* All **Feature**s _can have_ a set of one or more spatial-temporal **settings**, each consisting of a **geometry**, and optional **when** and **properties** objects of any length. These serve to articulate changes to the feature over time.

The **geometry** object in a Topotime **Feature** or  **setting** takes the same form as GeoJSON, having a type such as Point, Polyline, or Multipolygon, and a set of sets of coordinate pairs, of any complexity and resolution.

The **when** object in a Topotime **setting** is a set of timespans, each of which can be singular, multipart, cyclical, or duration-defined. Timespans can be defined in terms of:

* a _start_ (**s**), optional _end_ (**e**) and a _duration_ (**d**), or 
* a _start_ (**s**), _end_ (**e**), and optional _latest-start_ (**ls**) and _earliest-end_ (**ee**) expressions
* further articulation of start and end ranges with any number of intermediary **sls** and **eee** expressions, respectively.

Values for the _start_, _latest-start_, _earliest-end_, and _end_ expressions can be:

* in ISO-8601 format (YYYY-MM-DD, YYYY-MM or YYYY), or pointers to other **Feature**s in the **FeatureCollection**
* prefixed by one of 4 operators, **_before_** (**<**), **_after_** (**>**), **_circa_** (**~**), and **_equals_** (**=**)

For example:

* **~1635-01** stands for 'circa January, 1653'
* **>23.s** stands for 'after the start of Feature 23 in this collection.'

##Relations

Relations between features can be expressed as properties, referencing ontologies such as CIDOC-CRM, or any other authority resource or vocabulary. De-referencing and interpretation of such properties will rely on external libraries and software beyond the scope of this work.
