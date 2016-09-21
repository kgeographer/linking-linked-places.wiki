The Topotime project is developing a data model, an extension to the GeoJSON data format (GeoJSON-T), a D3 timeline layout, and functions for representing and computing over complex spatial-temporal phenomena, particularly for historical applications. As its name suggests, Topotime aims to expand the notion of a _geographic feature_ to include temporal entities such as instances and flows of geographic movement, and historical periods. As such, its models and software treat the spatial and temporal attributes of geographic phenomena co-equally.

##GeoJSON-T: Adding time to GeoJSON
GeoJSON (and close cousin TopoJSON) are arguably the most commonly used formats for web mapping applications. It is therefore desirable that a new data format accounting for the temporality of geographic features do so by extending GeoJSON. Any existing (truly) GeoJSON-compatible software will interpret a GeoJSON-T data file normally, ignoring its extended elements.

GeoJSON-T compatible software would offer a range of functionality for rendering web maps and timelines, and computing over temporal expressions. Topotime v0.1 included some D3 JavaScript and Python code that worked with the earlier format. Updating/replacing those to fit the new model is under way.

##Basics
This project tries to accommodate the fact that many geographic features are "event-like" (e.g. crimes, tweets, and journeys) or otherwise inherently temporal (e.g. political boundaries, flows, or anything else that changes position or shape over time). In fact **__all__** geographic features have temporal attributes, whether or not we have that data or use them for a particular application. Likewise, many temporal things are inherently spatial (e.g. historical periods like _Bronze Age Britain_; see [the PeriodO project](http//perio.do), [Pleiades Period Vocabulary](http://pleiades.stoa.org/vocabularies/time-periods)). All events occur somewhere, with a spatial footprint we might like to map or analyze.

Like GeoJSON and the emerging GeoJSON-LD, GeoJSON-T represents collections of geographic features in a **FeatureCollection**, and its **geometry** element handles spatial attributes identically.

But unlike GeoJSON, a **Feature** in GeoJSON-T can be either an essentially spatial thing (a place) or temporal thing (period or events of any complexity). This difference requires extending the GeoJSON format in a few ways:


###Adding time

* A GeoJSON-T **Feature** can have optional temporal attributes, in a **when** element
* If a **Feature** has a single geometry, a **when** temporal element can be added as a sibling to GeoJSON's standard **type**, **geometry**, and **properties** elements
* If a **Feature** had multiple positions or extents over time, its **geometry** will be of type **GeometryCollection** -- an array of one or more **geometry** objects. Each of these must have a **when** temporal element, along with the standard **type** and **coordinates** elements.
* Each **geometry** in a **GeometryCollection** can have an unlimited number of **properties**, although these are outside the GeoJSON specification and, like **when** elements, will be ignored by existing GeoJSON-compatible software.

###Types of time

The **when** object in a GeoJSON-T **Feature** (or in a **geometry** within a Feature's **GeometryCollection**) is a set of one or more **timespans**, each of which can be singular, multipart, cyclical, or duration-defined. A **timespan** can be defined in terms of:

* a _start_ (**s**), optional _end_ (**e**) and a _duration_ (**d**), or
* a _start_ (**s**), _end_ (**e**), and optional _latest-start_ (**ls**) and _earliest-end_ (**ee**) expressions


Values for the _start_, _latest-start_, _earliest-end_, and _end_ expressions can be:

* in ISO-8601 format (YYYY-MM-DD, YYYY-MM or YYYY), or
* pointers to other **Feature**s in the **FeatureCollection**
* both of these can be prefixed by one of 4 operators, **_circa_** (**~**), **_before_** (**<**), **_after_** (**>**), and **_equals_** (**=**)

For example:

* **~1635-01** stands for 'circa January, 1653'
* **>23.s** stands for 'after the start of Feature 23 in this collection.'



##Movement Features
One important category of "event-like features" involve geographic movement, for which we are modeling three sub-types: **journeys**,  **flows**, and **historical routes**. An important related feature type are **ways**, the physical media upon which movement occurs (e.g. roads, rivers, canals, railways, and trails).

The following preliminary scope notes are intended to inform model and schema development.

###Journeys
A *journey* is a record of a particular event involving the movement of one or more participants between one place and another. Journeys are composed of one or more segments, each having a start (*source*) and  end (*target*). The geographic path or actual course of each segment may be known, or unknown and potentially estimated.

_**examples:**_  
The pilgrimage of the Buddhist monk Xuanzang, departing from Xi'an, China in 629 CE, winding through India extensively, and returning to Xi'an in 645.

A commercial voyage of unknown duration by one galea, captained by F. Morosi and sponsored by A. Morosini, between Venice and Cyprus, with one stop in Caput Malei, beginning 15 May 1323.


###Flows

A *flow* is a record of the magnitude of aggregated movement of something between two places during some period.

_**examples:**_  
Trade of commodities; migrations of people or animals; diffusion of information or cultural practices.

###Historical routes
A *historical route* describes a path or set of paths -- often named -- between one or more sources and one or more destinations, traveled by multiple unspecified individuals or groups over a period of time. Like journeys, historical route paths are comprised of one or more segments. A historical route may correspond with one or more _**ways**_ -- roads, rivers, canals, etc.

_**examples:**_  
The Silk Road, comprising numerous overland and maritime paths between Europe and Asia.

The Amber Routes, comprising three overland paths between the North and Baltic Seas and the Mediterranean Sea, used extensively between the Bronze Age and Medieval periods.


##Other Relations

Relations between features -- e.g. of containment or causality -- can be expressed as properties, referencing ontologies such as CIDOC-CRM, or any other authority resource or vocabulary. De-referencing and interpretation of such properties will rely on external libraries and software beyond the scope of this work.
