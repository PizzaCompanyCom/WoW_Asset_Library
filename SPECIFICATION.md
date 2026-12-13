# Approved specification
The following decisions define the first public release. All functions operate locally; GitHub is for software distribution, not classification data.

| # | Choice | Requirement |
|---|---|---|
|1|B|Multiple 3.3.5a clients, including modified clients; separate catalogs|
|2|D|Hybrid classification using local evidence, editable categories/tags, multiple memberships, preserved manual corrections|
|3|D|Full spatial analysis: maps, zones, subzones, XYZ, ADT tiles, counts, WMO doodads, radius, reverse lookup, custom territories, GM commands|
|4|D|Advanced scan manager: full, quick, incremental, selective, location, MPQ and rescan; pause/resume/cancel, background progress, errors, priority, duplicates, index repair|
|5|D|Multidimensional catalog: races/cultures, factions, object categories, styles, locations, expansions, custom assets, favorites, collections, unclassified, recently added|
|6|D|Intelligent hybrid search: local synonyms, fuzzy search, autocomplete, related assets, families, exclusions, saved searches/history, explanations; English/Russian queries|
|7|A|Local classification database only; no external or bundled verified asset catalog|
|8|C|Integrated 3D M2/WMO viewer with textures, animation, dimensions, camera controls, background and screenshot|
|9|A|Basic management: favorites, copy path, notes, basic collections and manual classification; no bulk editing or edit history|
|10|C|Integrated workspace, resizable panels, remembered window geometry|
|11|D|Full export, dependencies, reports, Noggit integration|
|12|A|Simple client selector; no comparison, transfer or cross-client search|
|13|A|Standard local storage and autosave; no built-in backup|
|14|A|Standard dark theme, no decorative themes|
|15|B|Automatic performance optimization, no manual performance profiles|
|16|B|Windows installer, bundled runtime, manual updates|
|17|B|Standard diagnostics, local logs, continue on individual errors|
|18|B|All discovered M2/WMO models; other formats only as supporting resources|
|19|D|Client analysis plus optional offline TrinityCore SQL/CSV import|
|20|D|Evidence-based independent confidence, contradictions, explanations, manual verification|
|21|B|Detailed location table; no interactive map|
|22|A|Single public release v1.0.0; internal development and testing allowed|

Catalog includes architecture, decorations, nature, characters, creatures, NPC models, mounts, weapons, armor, effects, particles, transportation and custom models. Unknown values remain unknown. Asset identity is the effective logical path within one client, not its category. No separate BLP, sound or DBC browser. No direct MySQL connection required. Removing a profile never deletes game files.
