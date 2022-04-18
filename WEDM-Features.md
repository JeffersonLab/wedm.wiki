# Supported EDM Features
1. Visibility PVs
1. Color PVs
1. Alarm PVs
1. Control/Indicator PV Readbacks
1. CALC PV Expressions (Inline)
1. Widget Stacking
1. Widget Grouping
1. Color Rules (Color File)
1. Local (LOC) Variables
1. Macros (Screen Parameters)

# Unsupported EDM Features
1. Writing to EPICS PVs -  The goal of wedm is to provide easy access to view screens from offsite or from a phone (presumably custom sized EDM screens).  However, controlling the machine remotely isn't a goal.  There are a few control widgets which can be rendered, but only LOC (local) PV actions are executed.
1. Executing scripts (Command widget) - except for [basic open webpage command](https://github.com/JeffersonLab/wedm/issues/27) 
