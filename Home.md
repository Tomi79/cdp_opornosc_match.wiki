Welcome to the cdp_opornosc_match wiki!

The idea of this projects is to created script which combine Promax Cdp database and resistivity  data which come from other source and return resistivity data organized in column format possible to load in to Promax.

Promax is a system for seismic data processing and data base extracted from it contain header, data and footer at the end. All data are organized in column mode. The keys data in columns are cdp_number, cdp_x position and cdp_y position. Occurs of other columns are possible. 

Resistivity data are organized in column mode. The goal is to add cdp_number it to resistyvity. The cdp_number are extracted from nearest cdp by matching nearest cdp x and y position.
