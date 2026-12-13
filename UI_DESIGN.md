# UI design
English, standard dark gray, neutral icons, readable type, restrained type/confidence colors (also text labels). Initial 1600×1000, minimum 1100×700. Remember geometry and splitter sizes; recover off-screen windows.

Top: client selector, add/remove profile, search, scan controls. Left: category tree and combined filters. Center: sortable model table (name, original path, type, culture, category, locations, count, confidence, favorite, tags, source MPQ). Right upper: interactive 3D preview; right lower: details, notes, evidence, dependencies and location table. Bottom: scan status, progress, counts and errors. Use virtualized/paged results. Provide empty/loading/error states and keyboard navigation.

Location table: map, map ID, zone, subzone, XYZ, ADT tile, rotation, scale, parent WMO, source; copy coordinates/GM command, filter, radius query, export area. No map canvas. Scan dialog exposes approved scan modes, pause/resume/cancel and logs. Settings include client paths, Noggit executable/project path, editable dictionary and custom categories/territories. Basic collections and favorites; no bulk classification editing. Diagnostics: copy error/open logs folder.
