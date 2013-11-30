Topotime data is principally represented in JSON (soon to be JSON-LD). Each Topotime data file holds one  _PeriodCollection_, which contains at least a **periods** array of one or more **_Period_**. Optional arrays include **relations** (one or more **_Relation_** between two Periods or between a Period and a Place or Actor), and respective **places** or **actors** arrays as required. Topotime data files (.ttj) can be rendered to interactive timelines in web pages by the Topotime D3 layout and analyzed by Python programs for computing closeness, temporal intersections and unions, and density.

Formatting examples appear in /data/topotime_format.json and other files in that folder.
### The elements of Topotime
#### Period

A **_Period_** is any temporal thing.  Periods can be typed with an optional _class_ designation; those recognized so far are _Event_, _HistoricalPeriod_, and _Lifespan_, which have distinctive qualities we may want to visualize or reason about differently.

#### PeriodCollection

A collection of Periods is a **_PeriodCollection_** (clever, eh?). Each Topotime data file consists of one PeriodCollection, which in turn contains one required **_periods_** array, and optional **_relations_**, **_actors_**, or **_places_** arrays.

#### Projection

Each PeriodCollection has a defined **_projection_**, with **_atom_**, **_origin_**, **_dateType_**, and **_scale_** attributes.

#### tSpan

Every Period has one or more **_tSpan_** describing its temporal extents. A tSpan is analogous to a geometrical expression describing spatial extents, common formats for which include GeoJSON, TopoJSON, WKT, KML, and Shapefiles.

A tSpan always has a Start (**_s_**), and may have Latest Start (**_ls_**), Earliest End (**_ee_**), and End (**_e_**). Additionally, Start/Latest Start (**_sls_**) and Earliest End/End (**_eee_**) can be specified to define curves at the beginning or end of tSpans, with arrays as described in the **Allowed Values** section below.

A Period is assumed to have occurred **throughout** the defined tSpan. If it happened **some time during** the tSpan, it is flagged with **during: True**.

> Standard { “s”: “_val_”, [“ls”: “_val_”, “ee”: “_val_", “sls”: “_val_”, “eee”: “_val_",] “e”: “_val_” }

> Duration { “s”: “_val_”, “duration”: “_val_” [, “minduration”: “_val_”] }

> During { “s”: “_val_”, “e”: “<val>, “duration”: “_val_”, “during”: True }

> Cyclical { “s”: “_val_”, [“ls”: “_val_”, “ee”: “_val_", ] “e”: “_val_”, "cduration": “_val_”, "cstep": “_val_”}

> Multi-part [ { “s”: “_val_”, [“ls”: “_val_”, “ee”: “_val_", ] “e”: “_val_” },  { “s”: “_val_”, [“ls”: “_val_”, “ee”: “_val_", ] “e”: “_val_” } ]

#### Allowed values (_val_)

##### s, ls, ee, e

- Any part of an ISO-8061 date ([-]Y{1,7}-MM-DD). That is, a positive or negative integer for year up to 7 digits, followed by one or both of two-digit month and day, with dash separators.
- Reference to tSpan[0] of another Period in the PeriodCollection, or part of one, and an operator indicating _before_ (**<**), _after_ (**>**), _about_ (**_~_**), or _equal_ (**=**); e.g. **_>37.e_** indicates "after the end of Period 37."

##### sls, eee

These can take two forms:

- An array of three values between 0 and 1, assumed to be Y values at 0.25, 0.5, qnd 0.75 of the distance between either **s** and **ls** or **ee** and **e**.

- An array of objects describing any number of interim points as percentages, ascending from [0, 0] or descending from [1, 1], in the form 

> "tSpans": [{ "s": "1412", "sls": [(0.10, 0.3), (0.33, 0.45), (0.55, 0.68), (0.78, 0.93)], "ls": "1425", "e": "1492-10-10" }]

##### duration, cduration, cstep

- An integer and _d_, _m_, or _y_ indicating days, months, or years respectively; e.g. 18m is 18 months (usually 18 * 30 days).

#### Event

An **_Event_** is a kind (sub-class) of Period. Events can be composite; that is, have sub-event parts. These relations are indicated in the **_relations_** array (see below). Part-of relations are distinguished from incidental temporal containment; they are authored assertions. An event can occur within the same period of time as another without being part of it in any sense. The set membership of composite events is a subjective matter, as are the definitions of events themselves.

#### HistPeriod

A **_HistPeriod_** is a kind of Period (a sub-class) . HistPeriods are meant to cover the case of named Historical periods, like "Early Dynastic Egypt," or the "Old Nubian Period", and can be composite; that is, have sub-HistPeriod parts. These relations are indicated in the **_relations_** array (see below). 
