# Supported EDM Features
1. Visibility PVs
1. Color PVs
1. Alarm PVs
1. Control/Indicator PV Readbacks
1. CALC PV Expressions (Inline Only)
1. Widget Stacking
1. Widget Grouping
1. Color Rules (Color File)

# Unsupported EDM Features
1. Writing to EPICS PVs -  The goal of wedm is to provide easy access to view screens from offsite or from a phone (presumably custom sized EDM screens).  However, controlling the machine remotely isn't a goal.  There are a few control widgets which can be rendered, but no actions can be executed.
1. Macros (Screen Parameters) - Just haven't gotten around to it yet
1. Local Variables - Just haven't gotten around to it yet
1. A handful of widgets - Just haven't gotten around to it yet
1. File-Defined CALC expressions - Just haven't gotten around to it yet
