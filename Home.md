Topotime is a data model, pragmatic JSON data format, D3 timeline layout, and functions for representing and computing over complex spatial-temporal phenomena, particularly for historical applications. Whereas Topotime v0.1 was focused on time, Topotime v0.2 models the spatial and temporal attributes of geographic features co-equally, and adopts the basic form of GeoJSON-LD.

##GeoJSON Compatibility
GeoJSON (and close cousin TopoJSON) are arguably the most commonly used formats for web mapping applications. It is therefore desirable that a new data model and format accounting for the temporality of geographic features do so by extending GeoJSON. A goal of this project is that any existing (truly) GeoJSON-compatible software will interpret a Topotime data file as GeoJSON, ignoring its extended elements.

Topotime-compatible software would offer a range of functionality for rendering web maps and timelines, and computing over temporal expressions. Topotime v0.1 included some D3 JavaScript and Python code that works with the earlier format. Updating/replacing those to fit the new model is the work before us.

##Basics
This project tries to accommodate the fact that many geographic features are "event-like" (e.g. crimes, tweets, journeys, trajectories) or otherwise inherently temporal (e.g. political boundaries, flows, or anything else that changes position or shape over time). In fact **__all__** geographic features have temporal attributes, whether or not we have that data or use them for a particular application. Likewise, many temporal things are inherently spatial (e.g. historical periods like _Bronze Age Britain_; see [the PeriodO project](http//perio.do), [Pleiades Period Vocabulary](http://pleiades.stoa.org/vocabularies/time-periods)). All events occur somewhere, with a spatial footprint we might like to map or analyze.

Like GeoJSON and the emerging GeoJSON-LD, Topotime represents collections of geographic features in a **FeatureCollection**, and its **geometry** element handles spatial attributes identically. 

But unlike GeoJSON, a **Feature** in Topotime can be either an essentially spatial thing (a place) or temporal thing (period or events of any complexity). This difference requires extending the GeoJSON format in a few ways:


###Adding time

* A Topotime **Feature** can have optional temporal attributes, in a **when** element 
* If a **Feature** has a single geometry, a **when** temporal element can be added as a sibling to GeoJSON's standard **type**, **geometry**, and **properties** elements
* If a **Feature** had multiple positions or extents over time, its **geometry** will be of type **GeometryCollection** -- an array of one or more **geometry** objects. Each of these must have a **when** temporal element, along with the standard **type** and **coordinates** elements.
* Each **geometry** in a **GeometryCollection** can have an unlimited number of **properties**, although these are outside the GeoJSON specification and, like **when** elements, will be ignored by exiating GeoJSON-compatible software.

###Types of time

The **when** object in a Topotime **Feature** (or in a **geometry** within a Feature's **GeometryCollection**) is a set of one or more **timespans**, each of which can be singular, multipart, cyclical, or duration-defined. A **timespan** can be defined in terms of:

* a _start_ (**s**), optional _end_ (**e**) and a _duration_ (**d**), or 
* a _start_ (**s**), _end_ (**e**), and optional _latest-start_ (**ls**) and _earliest-end_ (**ee**) expressions
* further articulation of start and end ranges with any number of intermediary **sls** and **eee** expressions, respectively.

Values for the _start_, _latest-start_, _earliest-end_, and _end_ expressions can be:

* in ISO-8601 format (YYYY-MM-DD, YYYY-MM or YYYY), or pointers to other **Feature**s in the **FeatureCollection**
* prefixed by one of 4 operators, **_circa_** (**~**), **_before_** (**<**), **_after_** (**>**), and **_equals_** (**=**)

For example:

* **~1635-01** stands for 'circa January, 1653'
* **>23.s** stands for 'after the start of Feature 23 in this collection.'



##Relations

Relations between features -- e.g. of containment or causality -- can be expressed as properties, referencing ontologies such as CIDOC-CRM, or any other authority resource or vocabulary. De-referencing and interpretation of such properties will rely on external libraries and software beyond the scope of this work.
