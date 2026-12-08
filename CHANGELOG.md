# Changelog

## v0.118.0 — 2026-12-08

- **Trees go into the Louped point cloud.** The trees the Point cloud tab
  finds go in with the cloud: each point keeps the tree it belongs to, and
  each tree its position, height, crown area and colour. The tick on the
  Louped tab says how many trees. It costs 2 bytes a point, so under the
  same 20 MB limit a cloud with true colour now keeps about 1.5 million
  points rather than 1.8 million.
- **A site can open on the 3D view or the point cloud.** The Louped tab
  has an **Opens on** choice (Map, 3D view, Point cloud: only those the
  site has), saved in the site's `job.json` as `view`. The client can
  still close it and use the map.
- **Louped viewer v0.23.0.** The point cloud has a **Trees** colouring
  (each tree its own colour, the colours inferrd. uses; grey below the
  crowns, brown ground). Clicking a point shows its height above ground,
  elevation and class, and the tree's height and crown area if it is in
  one. The viewer opens on the view the site's `view` names.

## v0.117.0 — 2026-12-08

- **A point cloud can go in a Louped site, with a fixed size limit.** With
  a small area loaded on the Point cloud tab, the Louped tab (a new site,
  or Update the site) has a tick to put it in, showing the point count and
  size first. A site takes at most 2 million points and 20 MB; a bigger
  cloud is thinned evenly to fit (every so many points, nothing chosen),
  and the tick says how much is kept. Each point keeps its position (to a
  few millimetres), height above ground (0.3 m steps), class and true
  colour, in one file, `images/pointcloud-1.bin`, so the Louped host takes
  it as it is. Updating with a new cloud replaces the old one. The site's
  hide list can leave it out (`_pointcloud`), and its source (LINZ LiDAR,
  CC BY 4.0) goes in About.
- **Louped viewer v0.22.0: a Point cloud button.** It opens the cloud in
  3D, coloured by height above ground, true colour, class or elevation,
  with point size, height exaggeration and a dark background, and a key
  and point count underneath.

## v0.116.0 — 2026-12-08

- **LiDAR ground change is its own layer.** With two surveys loaded,
  ground change (the latest bare ground less the earliest) used to be one
  of the LiDAR layer's views, so it could not be on with vegetation height
  change. It is now a layer of its own in the Layers panel, **LiDAR ground
  change**, on with whatever the LiDAR layer shows, with its own opacity,
  order, legend and loupe tick for Louped sites. The Ground change button
  under 3 · Layer is gone; the ground change table and the 3D view's
  Ground change colouring are as before; the 3D view's "As on the map"
  drapes it too. In a Louped site it keeps the id the Ground change view
  had, so updating a site refreshes its ground change layer rather than
  adding a second.

## v0.115.0 — 2026-12-08

- **The map's on and off carry over to the Louped site.** A layer with
  the loupe tick but switched off on the map used to be skipped when
  making or updating a site. Now it goes in, switched off: the client sees
  it in the Layers list and can turn it on. A ticked layer that is on goes
  in switched on. So set the map up as the client should first see it,
  then update. **On when the site opens** on the Louped tab still changes
  any of them afterwards, until the next update from the map.

## v0.114.0 — 2026-12-08

- **Layers can start off in a Louped site.** The Louped tab lists the
  site's layers under **On when the site opens**; untick one and it is
  still in the site, in its Layers list, but switched off until the
  client turns it on (Louped viewer v0.21.0). Everything starts on as
  before unless unticked. The 3D flags follow the Points of interest
  layer: off with it, back when it is switched on. Put the site online
  again for the client to see the change.

## v0.113.0 — 2026-12-08

- **Louped viewer v0.20.0: flags in 3D.** Points of interest sent to a
  client site (the Points of interest layer with the loupe tick) now stand
  up from the 3D model as named white flags on poles, as in inferrd.'s own
  3D view, on the ground or the tree tops as the model shows. A **Flags**
  switch in the 3D bar turns them off and on (remembered on that device);
  it only appears when the site has points. Sites pick this up when next
  updated from inferrd.

## v0.112.0 — 2026-12-08

- **Points of interest go into Louped sites.** The points you put on the
  map (such as the tallest tree) are now a layer, "Points of interest", in
  the Layers panel: a small dot under each flag, named. Give it the loupe
  tick and the points go across to the client site with their names; it
  updates as you add, move, rename or remove points.
- **Infrared layers say what they show.** "Change between two dates"
  now names its index and dates (for example "NDVI, 3 March 2019 to
  5 March 2025 (images within 30 days of each)"), the index preview its
  index, year and months, and the condition trend its years and area,
  in the Layers panel and in Louped sites, which use the same names.

## v0.111.0 — 2026-12-08

- **Private layers go into Louped sites when ticked.** A private layer
  with the loupe tick in the Layers panel used to be left out every time;
  now it goes across like any other ticked layer, so traplines from a GPX
  can sit on the client site with the areas and LiDAR. Without the tick it
  stays out. It is cut to the areas like the other layers, keeps its
  names as labels, and is listed in the sources as your own file.

## v0.110.0 — 2026-12-08

- **GPX waypoints come in too.** A GPX of waypoints only, such as a
  trapline, used to be refused. Each waypoint is now a 4 m circle round
  it (private layers draw only lines and shapes; click one for its name
  and description), and the numbered waypoints of each line ("Rimu 1",
  "Rimu 2"…) are joined in number order, so the line can be measured
  against the LiDAR tall trees. The join is only the number order, not
  the walked track. Files with tracks or routes keep those as the lines,
  with their waypoints as circles.

## v0.109.0 — 2026-12-08

- **GPX files as private layers.** The Layers box on the Inputs tab now
  takes GPX as well as GeoJSON, KML and KMZ, so GPS tracks can sit on the
  map beside the LiDAR tall trees. Each track or route becomes a line named
  as in the file; waypoints are points, which private layers don't draw,
  so they are left out.

## v0.108.0 — 2026-12-04

- **Cut an area by some classes of a reference layer.** In the ✂ dialog,
  a reference layer now has **Pick classes…**: it lists the layer's
  classes under the area (for LCDB, the 2023 land cover: Indigenous
  Forest, Mānuka and/or Kānuka and so on) with how many shapes each has,
  and the cut keeps only the ticked ones. The ticks are remembered for
  that layer.
  - A big area holds more shapes than LRIS returns at once (1,000), which
    used to stop the cut. The shapes are now fetched a quarter of the box
    at a time, and quarters of those, only where the area is, up to 64
    requests; shapes on the edge of two quarters are kept once.
  - Keeping the inside of many shapes cuts each one on its own instead of
    merging them all first, so a catchment's forest cuts quickly.

## v0.107.0 — 2026-12-04

- **LiDAR: tallest trees over a big area.** A new section 4 on the LiDAR
  tab, for areas too big to load at 1 m, such as a catchment's native
  forest (✂ the catchment by LCDB Indigenous Forest first).
  - It reads the 1 m bare ground and surface only under the areas, one
    0.5 × 0.5 km block at a time, so forest cut from a catchment
    downloads only the blocks it touches, not the whole catchment.
  - Heights are worked out at 1 m, power lines and pylons left out as
    above. Each map cell keeps its tallest point, so tall trees aren't
    averaged away as they are when a big area loads at 16 m. Cells are
    as fine as memory allows: 1 m for small areas, 4 m for about
    10,000 ha of forest.
  - **Check the size** reads only the files' headers and says how many
    blocks and how many MB it will download, before anything is read.
    **Read the LiDAR** shows progress and time to go, and Stop keeps what
    was read so far.
  - Results: canopy area at 1 m over 5, 12, 20, 25, 30, 35 and 40 m;
    the tallest tree tops (the highest point within about 8 m), the top
    ten as links that zoom to them; and a CSV of up to 200 tree tops.
  - The pink cut-off is a slider (default 25 m) and redraws at once.
  - With the cache folder on, a second run reads everything from the
    folder.
  - Load LiDAR's "too big" message now points to it.

## v0.106.0 — 2026-12-04

- **The cache folder now keeps map tiles too.** The aerial basemap tiles
  and Earth Engine's map layers (index preview, change, trend, and the
  report maps) are kept for a year and read from the folder first.
  Earth Engine tile links change every visit, so its tiles are matched on
  the image and colours being drawn plus the tile's position, not the
  link. The Cache window counts them separately.
- **LINZ aerial basemap.** A basemap switch at the bottom left of the map
  picks Esri (world) or LINZ (New Zealand) aerial imagery. The first time
  LINZ is picked it asks for a LINZ Basemaps API key, which is kept in
  this browser only, never in the page. The choice is remembered.

## v0.105.0 — 2026-11-19

- **Cache folder.** A new 💾 Cache button in the header. Pick a folder, on
  an external drive for example, and inferrd. keeps a copy of what it
  downloads there. Next time it reads the copy first and only downloads
  what isn't there.
  - Kept for good: LINZ LiDAR and aerial imagery tiles, and OpenTopography
    point cloud chunks and tile indexes. Published surveys don't change.
  - Fetched again after 30 days: the LINZ and OpenTopography catalogues,
    reference layers (ArcGIS, LRIS), geology, erosion and Macrostrat.
    Error answers (which ArcGIS and LRIS send as normal replies) are never
    kept. The LRIS key is left out of what's stored.
  - Earth Engine results are kept for a year, matched on the whole
    computation, so a change to the area or a setting is a new request.
    Analyses that run up to today get a new request each day.
  - With no connection, an expired copy is used rather than failing.
  - Not kept: map tiles. The basemap's terms don't allow it, and Earth
    Engine's tile links expire within hours.
  - The folder is remembered. Each visit the browser may ask to use it
    again (press Allow); Chrome can remember "allow on every visit". If the
    drive isn't plugged in, inferrd. downloads as usual, and Try again
    picks the drive up once it's back.
  - The Cache window shows what this visit read and kept, how much the
    folder holds, and has Clear and Stop using it.
  - Chrome and Edge only. The button doesn't show in other browsers.

## v0.104.0 — 2026-11-16

- Point cloud, 3D: the ground can be a **surface**. The Hide ground
  tickbox is now a **Ground** picker: Points, Surface or Hidden.
  - **Surface** is the ground model the heights are measured from: ground
    returns averaged per 1 m cell, with gaps filled from the cells round
    them. It covers the area only, in earth brown, shaded from the
    north-west so gullies and ridges show.
  - Over very big areas the surface is coarser, to keep it light.
  - Works with Show (for example Up to 5 m on a surface), in both views,
    and is remembered. A saved Hide ground carries over as Hidden.

## v0.103.1 — 2026-11-16

- Point cloud: **Tallest** is now the tallest tree found, its highest
  return, and it agrees with the LiDAR tab. It was the height that only
  0.1% of returns stand above, which in a big area of tall trees cut off
  the tallest. One 6 ha pine block showed 45.1 m against the LiDAR tab's
  53.4 m. It now shows 53.3 m; the small gap is the 1 m grid against single
  returns.
- Trees: the colour split no longer splits one crown into two trees whose
  tops are side by side. The two parts' tops must now stand at least as
  far apart as tops are looked for. In the same block, side-by-side pairs
  went from 72 to 1, and trees from 885 to 801. Scores against the dotted
  trees held or improved: Area 5 26 of 45 found, Area 2 15 of 19.

## v0.103.0 — 2026-11-16

- Point cloud, 3D: a new **Show** picker takes the canopy away, to see the
  subcanopy and understorey:
  - **Under the trees found** leaves out each tree found, from its crown
    down to its lower limit (30% of its height, at least 2 m). What grows
    beneath it, and in the gaps, stays.
  - **Up to 2, 5, 10, 15 or 20 m** leaves out everything higher above the
    ground.
  It works with any colours, with Hide ground, and in both views side by
  side, and is remembered like the other view settings.

## v0.102.1 — 2026-11-16

- Point cloud: **4 · Check the trees** (dotting trees, scoring and tuning
  to them) is hidden for now, along with the "Your tree dots" map layer.
  Trees are found with the defaults tuned in v0.102.0; any settings tuned
  earlier in a browser are no longer applied. The code stays, behind
  `PC_DOTS_ON`, to bring back later.

## v0.102.0 — 2026-11-16

- Point cloud, trees: better defaults, learned from 64 trees dotted by hand
  in two Gisborne 2023 blocks (Area 5, 45 trees; Area 2, 19 trees).
  - **Split by colour:** where one smooth canopy holds two trees that height
    can't tell apart, a crown with two clearly different colours (each part
    at least 25 m² and reaching 85% of the crown's top) is split in two.
    Most missed trees in Area 5 shared a crown with a neighbour and no dip
    between them, but differed in colour (ΔE about 6 between trees, about 1
    within one).
  - **New defaults:** tops 35% of the top's height (was 45%), colour 8.
  - **Scores against your dots, before → after:** Area 5, 19 → 27 of 45
    found; Area 2, 12 → 13 of 19 found, with 21 trees found in the patch
    (was 20).
- Checking against dots is fairer to wide crowns. A dot counts as found
  when it falls in a crown found (one dot to a crown), rather than within
  3 m of its top. Only trees inside the patch you dotted count against the
  score. The photo's shift is searched for and kept only when it clearly
  matches more.
- Tune tries a wider range of settings (three rounds) and colour settings
  down to 5.

## v0.101.1 — 2026-11-16

- Point cloud: checking the trees against your dots is now step **4 · Check
  the trees** in the Point cloud panel, under Load. It was a card at the
  foot of the results, easy to miss. With several areas loaded, it has its
  own "Dot trees in" picker, which stays in step with "Details, trees and
  3D for".

## v0.101.0 — 2026-11-16

- Point cloud, trees: check and tune the trees found against your own dots.
  The new **Check the trees against yours** card, under Trees:
  - **Dot trees on the map:** click each tree top you can see on the aerial
    photo, inside the area. Click a dot again to remove it.
  - **Score:** how many of your trees were found, and how many of the trees
    found are yours, matched within 3 m. The photo's shift from the LiDAR
    (the median offset from dots to the nearest tops) is measured and
    allowed for. On the map, dots for trees not found are red.
  - **Tune to my dots** (10 or more dots) tries each setting in turn, twice
    round, and keeps whichever matches best: the tree-top window, the dip
    that joins crowns, the crown edge thresholds, and colour.
  - **Use these settings** applies them to every point cloud in this
    browser. **Back to the defaults** undoes it.
  - Dots stay in this browser, and **Download dots** saves them as a CSV.
- Colour: where a survey carries photo colour, two touching crowns can be
  kept as separate trees when they differ in colour (hue in full,
  lightness at half). It's off by default and offered by the tuning, since
  native canopy often shows crowns by colour more than by height.
- The settings are now passed to the tree-finding, and the canopy height
  model is built once per point cloud, so tuning takes a few seconds.

## v0.100.0 — 2026-11-16

- Point cloud, trees: new crown method, after Dalponte & Coomes (2016) as in
  lidR's its_dalponte2016. It ranked near the top against labelled broadleaf
  forest (Cao et al. 2023).
  - Every tree top grows its crown at once, taking canopy above 45% of the
    top's height and 55% of the crown's mean height. A second pass takes the
    bumps within a crown that the first couldn't climb to.
  - Two crowns are joined only where the canopy dips less than 1 m (or a
    tenth of the lower tree) between their tops, and only when the lower top
    is within the taller crown's reach.
  - Before, a top too close to a taller one was dropped, and its crown was
    left grey.
- Tested on Gisborne 2023:
  - Pine over kohekohe: 116 trees (was 90). Grey returns above 5 m fell from
    40% to 10%, and above 20 m to 0.4%. What grey remains is mostly the
    kohekohe under the pines.
  - Native forest: 81 trees (was 61). Grey returns above 5 m fell from 31%
    to 10%.

## v0.99.0 — 2026-11-16

- Draw to select now asks. Draw a shape round a QEII covenant, a PMA or any
  other area of a ticked reference layer, and a popup on your shape offers
  **Use the covenant instead** (adds it and removes your shape), **Add it as
  well**, or **Keep only my shape**. Before, the areas inside were added
  automatically and the message, with its "remove my shape" button, went to
  the Infrared tab's status bar, which isn't shown on the Layers, Inputs,
  Biodiversity or Louped tabs. On those tabs the covenant was added with no
  word. The popup shows on every tab and pans clear of the Layers panel.

## v0.98.1 — 2026-11-16

- Point cloud, 3D: fixed the view running off the bottom of the screen on
  displays scaled over 100% (it came in with the side-by-side views in
  v0.97.0). The drawing surface is now pinned to the view, so it can't
  push the view taller.

## v0.98.0 — 2026-11-16

- Point cloud: compare one area between two dates. Areas loaded from one
  survey now stay loaded when you pick another survey and load again (up to
  six area and survey pairs; past that, the earliest loaded go). The density
  chart shows both dates. **Compare 2 side by side in 3D** starts with the
  area at its two dates, lined up, and with Move together on, both views
  stand at the same spot. The pickers and the 3D title name the survey
  once more than one is loaded.
- When one area's two dates differ more than twofold in point density, the
  status warns that the sparser survey sees less of the lower layers.
- The map shows the trees of the survey picked under "Details, trees and 3D
  for", so two dates don't pile up on each other. The trees CSV has every
  loaded area and survey.

## v0.97.1 — 2026-11-16

- Point cloud, 3D side by side: with Move together off, the view under the
  cursor is the one steered (drag, scroll, double-click and the walking
  keys), with no click needed first. A drag that strays over the other view
  keeps steering the view it started in. The footer says which mode you're in.

## v0.97.0 — 2026-11-16

- Point cloud, 3D: **Compare 2 areas side by side in 3D** opens two views,
  each showing its own area. With three or more areas loaded, you pick which
  two at the top left of each view. With **Move together** on (the
  default), turning, zooming, standing and walking in one view does the
  same in the other, from the same place in each area, each at 1.5 m above
  its own ground. Turn it off to steer each view on its own: the view
  clicked is the one steered. The height colours use one scale for both
  views, so the same colour is the same height in each.
- Point cloud, Load: adding an area now reads only that area. Areas already
  loaded from the same survey stay as they are. The button says "for the
  new area" and the status gives only the new download; once every area is
  loaded it reads "All areas loaded".

## v0.96.1 — 2026-11-16

- Point cloud: Load now loads every drawn area (up to six) in one go, so
  their density profiles are compared after a single click. Before, only
  the area picked under 1 · Area loaded. The sizing and the button give the
  total download for all the areas, and any area the survey has no points
  over is named and left out. When there are more points than the 3D view
  can hold, the same even share is kept in every area, so they still compare.
- A "Details, trees and 3D for" picker in the results chooses which loaded
  area the figures, tables and 3D view show. The map shows every area's
  trees, and the trees CSV has every area, with an area column.

## v0.96.0 — 2026-11-16

- Point cloud: **Density by height**, a chart in the results. Height above
  ground (m) up the side, and across, each metre's layer density: the
  returns in it as a share of the pulses that got down to it (the metre and
  everything below, ground included). Or switch it to each metre's share of
  all returns. Every area loaded keeps its line, in its area's colour, so
  loading a second area lays the two profiles over each other (up to six;
  the ✕ takes one off; an area removed or reshaped drops out). The scale
  fits the layers above 1 m, and the bottom metre is clipped and labelled
  when it's off the scale. Download CSV gives every area's profile, metre
  by metre.
- Tested in Gisborne 2023: pine over kohekohe shows its crown layer at 25 to
  40 m over a thin midstorey; native forest is densest at 2 to 15 m.
- The load message now says the results are below, not on the right.

## v0.95.2 — 2026-11-16

- Point cloud, Each tree: the colours are no longer named after birds, in
  the 3D legend, the map dot popup or the help. The colours stay the same.

## v0.95.1 — 2026-11-16

- Point cloud, Each tree: the trees now take the colours of New Zealand
  birds (kererū green, purple and beak, tūī blue, teal and violet, kea olive
  and underwing, kākāpō lime, kākā red, kōtare blue and orange, ruru eye),
  13 in all, and no two touching crowns share one (each tree takes the
  first colour no neighbouring crown has). Browns and greys stay for the
  ground and what's below the crowns. The map dots match, and clicking near
  one names its bird colour.

## v0.95.0 — 2026-11-16

- **Each tree, from the point cloud.** Loading a point cloud now finds the
  trees in it: a 0.5 m canopy height model from the highest return in each
  cell (lightly smoothed); tree tops as the highest cells within a reach
  that grows with height (1 m + 8% of the height, 1.5 to 5 m), kept as
  separate trees only where the canopy dips between them by 1.5 m or a
  fifth of the lower one; crowns grown downhill from each top (a
  watershed), down to 2 m or a third of the top, and no further out than
  1.5 m + 30% of its height. Each return in a crown and above that floor
  takes the tree; a tree's height is its highest return.
- 3D view: **Colours: Each tree**, every tree its own colour, with what's
  below the crowns grey.
- Results: a Trees table (count, a hectare, median and tallest, by height
  class with median crown area) and **Download CSV** of every tree (NZTM
  and lon/lat of its top, height, crown area).
- Map: **Trees from the point cloud**, a dot on each tree top in its 3D
  colour, switched on when trees are found, thinned on screen at 8 px;
  click near one for its height and crown.
- Tested in Gisborne 2023: 1 ha of mature pine over kohekohe gave 90 trees,
  76 over 40 m, tallest 51.3 m (the pines), the kohekohe under them not
  counted; 0.5 ha of native forest gave 61 canopy trees (124 a hectare),
  median 17 m. Takes well under a second on top of the load.

## v0.94.0 — 2026-11-16

- **Point cloud**, a new tab after LiDAR: the full LiDAR point cloud for one
  area, every return of every pulse, from OpenTopography's copy of LINZ's
  surveys (LAZ, CC BY 4.0). It lists the surveys with points over the area
  (OpenTopography's catalogue), finds the tiles from each survey's tile
  index, and reads only the 50,000-point chunks the tiles' .lax spatial
  indexes say hold points under the area, with HTTP range requests. The
  LASzip chunk table is decoded in inferrd.; the points with laz-perf 0.0.6.
- **Sized up before loading**: the exact download (from the chunk tables)
  and the points expected. Points are stored by flight line, so even a
  small area needs a good share of a tile (0.5 ha in Gisborne 2023: 20 MB,
  157,000 points, 5 s; 36 ha: 194 MB, 11 million). Over 100 MB it warns;
  over 1.5 GB or 300 ha it won't load. Over 8 million points it keeps an
  even share, so the 3D view keeps up. Noise classes are left out.
- **Results**: area, points, pulses and ground returns per m², understorey
  density, the tallest returns, and where the pulses stopped: returns in
  each height band above the ground with each band's layer density (its
  returns as a share of those that got down to it). Also returns (only,
  first, in between, last) and classes. Heights are above a 1 m ground made
  from the ground points, gaps filled from round about.
- **View in 3D**: points coloured by height above ground, true colour (the
  survey's RGB), class, return or intensity; hide ground; point size; black
  background. Overview to turn round, or **stand at 1.5 m**: double-click
  anywhere (or press Stand), drag to look about, W A S D or the arrows to
  walk (Shift faster), the eye kept 1.5 m above the ground as you go; Esc
  goes back to the overview.

## v0.93.0 — 2026-11-15

- **Trees above the canopy**, a new LiDAR layer in the Layers panel: a pink
  dot on each tree that rises at least 2, 3, 5, 8 or 12 m (5 by default)
  above the canopy round it, so emergents over a forest and lone trees in
  open ground stand out, and an even canopy gets no dots. Same method as
  howtall: a tree top is a cell over 5 m that's the highest within 2 m; the
  canopy round it is the 95th-percentile height in a ring 8 to 20 m out
  (gaps and water count as open ground); two tops count as separate trees
  only if the canopy dips between them by at least 2 m or a quarter of the
  lower one. Clicking near a dot adds the tree's height and how far it rises
  to the heights popup.
- Dots are thinned on screen at 10 px, tallest kept, and redrawn on zoom, so
  a big area zoomed out isn't solid pink; the layer's note says how many
  more show zoomed in. Up to 5,000 trees an area.
- Tested on Bay of Plenty forest: an 800 m square at 1 m takes 30-100 ms
  (820 trees at 2 m above the canopy, 375 at 5 m, 58 at 12 m); a 2.8 km
  square at 2 m takes about 0.3 s.

## v0.92.0 — 2026-11-15

- **inferrd. moves to https://inferrd.rutherfordecology.co.nz/** (CNAME file;
  the github.io address now redirects there). Exported reports, area files and
  the in-app citation give the new address. Saved reports, areas and the
  access key are kept by the browser per address, so they don't carry over:
  sign in again with the access key on the new address.

## v0.91.1 — 2026-11-15

- **Sign-in Worker accepts inferrd.rutherfordecology.co.nz** as well as the
  github.io address (deployed), ready for the move to inferrd's own address.
  louped-admin was updated the same way (catchment_reports v0.18.1).

## v0.91.0 — 2026-11-13

- **Louped viewer v0.19.0: click the 3D model for what's there.** As on
  the map, a click (not a drag) on a client site's 3D view shows the
  species records, the layer features and the location at that spot,
  plus its height above sea level from the LiDAR.
- **Louped viewer: species dots in 3D are small**, as in inferrd.'s own
  3D view (v0.87.0): at most 9 m in radius, not their screen size.
- **Bare ground (and the other LiDAR views) as their own Louped layers.**
  The LiDAR layer shows one view at a time: vegetation height, bare
  ground, surface, elevation or change. Each now goes into a client site
  as a layer of its own, so a site can have vegetation height and bare
  ground both: choose Bare ground on the LiDAR tab, then Update the site.
  Before, every view went in as the same layer and replaced the last one.

## v0.90.0 — 2026-11-13

- **Updating a Louped site says what happens to the LiDAR.** The Update
  the site box on the Louped tab now says whether it will add the LiDAR
  heights for the 3D view (and from which survey), replace the ones the
  site has, or that none are loaded, with a link to the LiDAR tab. The
  button now also shows when only LiDAR is new, and the message after
  updating says the heights went in.

## v0.89.0 — 2026-11-13

- **Making a new Louped site is clearer.** The name you type is turned
  into a web address as you type (kaiti_hill becomes kaiti-hill), and
  the address is shown under the box, with a note that it's a new site
  and the others aren't changed. Before, a name with an underscore,
  space or capital was refused, and the message sat lower down the panel
  where it was easy to miss. Any error now scrolls into view.
- **A new site is titled from the name you typed** (Kaiti hill), not
  from the open report's title, so it no longer looks like the last site.
  The title can still be changed under Wording.

## v0.88.0 — 2026-11-13

- **All or none for the reference layers.** The Reference layers heading
  in the Layers panel (and on the Layers tab) has "all" and "none" to
  show or hide every reference layer at once, and each group (GDC, QEII,
  NIWA, Manaaki Whenua…) has its own.

## v0.87.0 — 2026-11-13

- **The layer check is part of the report.** Gather the facts on the
  Report tab now runs occurd.'s layer check on the report's areas, with
  a fact for each reference layer an area falls in and one listing the
  layers with nothing. Export for report includes
  `layer_check_<date>.csv`, the same file occurd.'s Projects > Layers
  check makes, and `summary.json` names it with the register version.
  Before this, a report export had no layer check at all.
- **Locked reference layers are no longer skipped silently.** If the
  Layers password hasn't been entered, the fact sheet says the layer
  check was not run, the Report tab shows a warning, and the export
  lists the CSV as missing. The map's Check areas button says so too.
- **The layer check sits on the Layers tab**, as it does in occurd.:
  its own button (no Earth Engine needed), the results by area, and the
  CSV. Its results used to show on the Trees & water tab.
- **Louped viewer v0.17.0: taxa groups on and off.** Each group in a
  client site's species list (birds, plants, insects…) has a tickbox that
  shows or hides its records on the map, as occurd.'s taxa filter does,
  with "all" and "none" above the list. A species clicked in the list
  still shows even if its group is off. Sites pick this up when they're
  put online again.
- **Species dots in the 3D view are small again.** Dots were drawn at
  their screen size at the map's zoom, so with the map zoomed out each
  record covered tens to hundreds of metres of terrain. A dot is now at
  most 2 m per pixel of its radius (8 m for a species record).

## v0.86.0 — 2026-11-09

- **The Land cover tab is now Trees & water.** With the land cover
  layers gone (v0.85.0) it holds tree cover loss, canopy height and
  surface water, so it is named for them: the tab, its group in the
  Layers panel, the ✂ cut list, the report's checks and fact sheet, and
  the About page. Its CSV is now `<area>_trees_water.csv`.

## v0.85.0 — 2026-11-09

- **Land cover tab: the global land cover and fire layers are gone.** ESA
  WorldCover 2021, Dynamic World land cover change, and fire (MODIS burned
  area and FIRMS detections) are no longer checked, mapped, offered to ✂
  cut an area, put in the report's fact sheet, or credited in Louped sites.
  For New Zealand, LCDB v6 (Manaaki Whenua), already among the reference
  layers, says what covers the land better than either global map, and
  fires big enough for 500 m and 1 km cells are rare here. The tab keeps
  tree cover loss (Hansen / UMD), canopy height (ETH Zürich) and surface
  water (EC JRC), and its checks are quicker without the fire years.
  Louped sites already online keep any of these layers they have until
  they are made again from the map.

## v0.84.0 — 2026-11-09

- **Every Explanation starts closed.** They used to remember being opened,
  by their place on the page, so adding the Inputs tab left some open (or
  the wrong ones). Now each starts closed on every visit; open one when
  you want it. The Report tab's list of occurd. files is no longer hidden
  behind an Explanation toggle.

## v0.83.0 — 2026-11-09

- **Inputs tab lists what's in, to remove as you go.** Under each box is
  what the app holds now, with a count: the areas on the map (click a name
  to zoom to it), the occurd. files in the open report, and the private
  layers in this browser. Each has a **remove** link (✕ on the occurd.
  cards), and **remove all** appears once there are two or more, after
  asking. Private layers are listed once the reference layers are
  unlocked.

## v0.82.0 — 2026-11-09

- **Inputs tab: every file goes in one place.** A new first tab,
  **Inputs**, has three drop boxes: **Areas** (KML or KMZ, each polygon
  placemark an area), **Species records from occurd.** (the occurd. CSV
  exports, kept with the open report) and **Layers** (GeoJSON, KML or KMZ
  as a private layer, once the reference layers are unlocked). Drop on a
  box, click it to choose files, or drop anywhere on the tab and each file
  goes by its type (a KML as areas). It lists the areas on the map, the
  occurd. files (with any that couldn't be read, and why) and the private
  layers, each removable. The same inputs are gone from the other tabs:
  the KML box under Areas of interest on Infrared, Load KML and the occurd.
  drop box on Report, the occurd. drop box on Biodiversity, and Add a
  private layer in the reference layers. Each of those places now links to
  the Inputs tab; Report still shows which occurd. files the report holds.
  Dropping a file on any other tab does nothing.

## v0.81.0 — 2026-11-08

- **Louped: layers stop 2 km past the areas.** A client site used to get
  every feature of a layer that touched an area, whole, so plan zones,
  PMAs and catchments ran across the district. Every layer is now cut to
  the areas plus 2 km: polygons and lines are trimmed at that edge, points
  outside it are left out, and picture layers are taken over that box.
  Reference layers are also looked up over the 2 km, so features just
  outside an area are included. A layer with nothing within 2 km is listed
  as left out. Species records are not cut. Sites already online get this
  when you update them from the Louped tab and put them online again.

## v0.80.0 — 2026-11-08

- **3D view: the sides have a vertical only at each corner.** The wire
  under an area no longer drops a line every few metres around the edge.
  It still follows the area's edge on top and the same outline on the
  base, and joins them with one vertical at each corner: a point where the
  outline turns by 20° or more. A drawn rectangle gets four; the small
  bends of a traced or buffered edge get none. Same in the Louped viewer
  (`louped/index.html`, now v0.16.0). Sites already online get it when you
  put them online again.

## v0.79.0 — 2026-11-08

- **Louped viewer v0.15.0: layers in the 3D view.** A **Layers** button in
  the 3D view's bar lists the map's layers and base maps: tick or untick
  one and the model is redrawn with it, keeping the view where it is. It
  switches the layer on the 2D map too, so the two stay the same. Species
  records aren't draped. Sites already online get this when you put them
  online again.

## v0.78.1 — 2026-11-08

- **Fix: the Louped 3D view.** It stopped with "src is not a function" in
  the Louped tab's preview and on sites put online from the tab, since the
  viewer's v0.14.0: the 3D view's settings were named `src`, hiding the
  function that finds the LiDAR height files. Viewer (`louped/index.html`)
  now v0.14.1. Sites already online get the fix when you put them online
  again (Put the changes online).

## v0.78.0 — 2026-11-08

- **Layers tab.** The reference layers (GDC, QEII, Te Puni Kōkiri, NIWA,
  Manaaki Whenua, and your private layers) move out of the map's Layers
  panel into a tab of their own, with the unlock and Add a private layer.
  It also lists every layer the other tabs have made, by tab, so anything
  can be switched on from one place. Each row keeps its eye, opacity and
  Louped tick.
- **The map's Layers panel is about the open tab:** its own layers (on the
  Biodiversity tab, just its selections), then **Also on the map**:
  whatever else is switched on, from other tabs or the reference layers.
  Layers that are off and belong elsewhere are no longer listed there.

## v0.77.0 — 2026-11-08

- **Biodiversity tab.** Add occurd. "Occurrences CSV" exports (drop them on
  the tab), then choose what to map from the whole dataset:
  - **Selections:** each one is a layer on the map, under Biodiversity in
    the Layers panel, in its own colour. A report with records starts with
    "All species records"; **+ New selection** makes more.
  - **Choose:** a name and colour; search by scientific or common name;
    years from and to; tick groups (birds, plants, insects…), NZTCS
    status, establishment (native or introduced) and occurd. polygon, each
    with how many records it holds. Nothing ticked in a group means all of
    it.
  - **Below the map:** the taxa in the selection with their group, status,
    record count and years. Untick a taxon to leave it out; click its name
    to zoom to its records. Click a record on the map for its details.
  - The files are the open report's, so the Report tab's fact sheet uses
    the same ones; selections are saved with the report.
- **Louped:** species records now come from ticked selections, like any
  layer: tick a selection in the Layers panel's Louped column and it goes
  into the site as species records (the client's viewer shows them as
  before, threatened and at-risk taxa first). Untick it and the next update
  takes its records out. Records already in sites from before stay, with
  their own tick in the Louped tab.

## v0.76.0 — 2026-11-08

- **A Louped column in the Layers panel.** Every layer has a tick box: tick
  the layers that belong in the client site, on any tab.
  - With a site open in the Louped tab, the ticks are that site's layers,
    saved with it. **Update <site>** at the foot of the panel (or **Update
    the site** in the Louped tab) adds the newly ticked layers, refreshes
    the rest from the map, and takes out the ones you unticked. A ticked
    layer that's switched off is left as it is; ticking a layer switches it
    on. Sites made before this count the layers already in them as ticked.
  - With no site open, the ticks are kept for the next site: **Make a
    client site from the N ticked**.
  - The Louped tab's own tick list now covers only what the map doesn't:
    species records, the 3D view and layers that aren't on the map now.
  - The last site open is found when inferrd. opens, so the ticks show
    straight away.
- **Report tab:** Export for Louped and Send to Louped are gone (the studio
  they sent to is retiring). The site's data can still be downloaded as a
  Louped package zip from the Louped tab, under More.

## v0.75.0 — 2026-11-08

- **Louped is part of the map now, not a separate step.**
  - **No folder to choose.** Sites are kept in this browser, ready whenever
    inferrd. opens on this computer, and the browser is asked to keep them.
    A folder (such as the studio's catchment_reports\sites) is still an
    option, under "Where sites are kept" at the foot of the tab.
  - **A button in the Layers panel:** "Make a client site from these" once
    there are areas and layers on, or "Add these to <site>" when a site is
    open. It goes to the Louped tab with the new site named after the
    report or the first area, or brings the layers into the open site.
  - **The tab compares the site with the map.** Layers (one section, in
    place of Data and In the client's view) names the map layers not in the
    site yet, with **Add them to the site**, or **Refresh from the map**
    when there are none. Replacing everything, and adding an older Export
    for Louped, are under More.
  - The last site you had open opens again.

## v0.74.0 — 2026-11-08

- **Louped tab: Put online** (phase 2 of Louped moving into inferrd.). The
  tab's Online section puts the site on louped.pages.dev/<site>/ itself,
  through the louped-admin Worker (Louped v0.15.0), with no studio and no
  deploy:
  - Enter your Louped key once (catchment_reports\cloudflare.json); this
    browser keeps it.
  - Choose who can see it: a list of emails or whole domains, or anyone
    with the link. Until Louped has a Cloudflare token, a new site is
    yours alone until you add people in Cloudflare; the tab says so.
  - **Put online** sends the client's files (hidden layers left out) and
    the viewer, then switches the site over in one step. **Put the changes
    online** does the same for a site already up; **Take offline** removes
    it (your copy in the folder stays).
  - The published `job.json` no longer carries your list of people or
    publishing notes.

## v0.73.0 — 2026-11-08

- **Louped tab** (phase 1 of Louped moving into inferrd.). Client sites
  built straight from the map, with no export:
  - **Folder:** sites live in a folder you pick (Chrome or Edge), laid out
    as the Louped studio's `sites` folder, so the studio's own folder works
    as it is. The browser asks once a session to open it again.
  - **Make a site from this map:** the areas, every layer that's on in the
    Layers panel (licences applied as in Export for Louped), the Report
    tab's occurd. records and any LiDAR heights loaded.
  - **Update from this map**, adding to the data (a layer already there is
    replaced) or replacing it; or from an older .louped.zip.
  - **In the client's view:** tick boxes to leave layers, species records
    or the 3D heights out; saved as you tick.
  - **Wording:** title, subtitle, client, date, introduction, areas name,
    About text, contact, LINZ aerial layer.
  - **Preview** in the results pane, exactly as the client gets it (hidden
    layers taken out, your private notes dropped, Esri base maps), or in a
    new tab.
  Putting sites online from the tab is phase 2; until then the studio's
  Put online publishes the same folder.
- **The Louped viewer now lives in inferrd.** (`louped/index.html`, Louped
  v0.14.0). With `#preview` it takes the site's files from the Louped tab
  instead of a server. Export for Louped, Send to Louped and the tab share
  one package builder (`loupedBuild`).

## v0.72.0 — 2026-11-08

- **Send to Louped.** Under Export for Louped on the Report tab: sends the
  same package straight into the Louped studio running on this computer
  (http://localhost:7884/), with no zip to download and drop. Pick a site:
  a new one (named after the report), or one already there, adding to its
  data (the default) or replacing it. The report's own site is picked when
  it has one. When it's sent, a link opens the site in the studio. If the
  studio isn't running, it says how to start it. On the published inferrd.,
  Chrome may ask once whether the page may reach devices on this computer's
  network: allow it.

## v0.71.0 — 2026-11-08

- **LiDAR heights in Export for Louped**, for Louped's 3D view. With LiDAR
  loaded, the package also carries each area's ground model, and its
  surface model if loaded, as lossless PNGs on the LiDAR grid (NZTM):
  `images/terrain-N-dem.png` and `-dsm.png`, height in centimetres above
  −1000 m across red, green and blue; transparent outside the area. The
  manifest lists them under `terrain` with the grid, the survey and the
  area outline. One survey per area: the one shown on the LiDAR tab.
  Grids wider than 2048 cells are thinned (the 3D mesh is coarser anyway).
  LINZ LiDAR, CC BY 4.0, as the LiDAR layer.

## v0.70.0 — 2026-11-08

- **Image layers in Export for Louped** (Louped phase 2). Every image layer
  that's on now goes into the package as a PNG with its bounds, as drawn
  on the map: the LiDAR layer (vegetation height, bare ground, surface,
  elevation, ground change) and the Earth Engine layers (index preview,
  change, condition trend, land cover, canopy height, tree cover loss,
  burned area, surface water, slope, aspect, elevation). The LiDAR picture
  is the one already drawn on the web map's grid; Earth Engine layers are
  read again as tiles over the areas, at the finest zoom (up to 17) that
  keeps a picture within 4096 pixels a side. Needs Louped v0.9.0.
- **Earth Engine layers are flagged in the licence check.** Their data is
  open, but the pictures are computed on Earth Engine under inferrd.'s
  non-commercial registration: fine for unpaid work, and a paid deliverable
  needs a commercial Earth Engine licence. The LiDAR layer is CC BY 4.0
  (LINZ) and is cleared.

## v0.69.0 — 2026-11-08

- **Export for Louped checks each layer's licence.** Every layer that can go
  into a package now carries its licence, read from the publisher's
  metadata on 8 November 2026, and the licence goes into the package's
  sources so Louped can show it.
  - **Left out, never packaged:** Potential vegetation of New Zealand and the
    Vegetative Cover Map (Manaaki Whenua). Both are under the Landcare Data
    Use Licence, which bars passing the data, or anything made from it, to
    third parties.
  - **Packaged but flagged** (no licence stated): Erosion susceptibility and
    Land use capability class (MPI's Erosion Susceptibility Classification,
    built on Landcare's NZLRI), and NIWA's "NZ river catchments, all sizes"
    (published from a staff account). The export status and the Louped
    studio list them so you can decide before a site goes to anyone. A layer
    not yet in the licence table is flagged the same way.
  - **Cleared, CC BY 4.0:** all GDC TRMP layers and parks, QEII covenants,
    NIWA large river catchments, LCDB v6, PAN-NZ, GNS QMAP geology, faults
    and landslides, and the LiDAR contours (LINZ). Threatened Environment
    Classification is CC BY 3.0 NZ.

## v0.68.0 — 2026-11-07

- **KML/KMZ box under Areas of interest,** as in occurd. Drop a KML or KMZ
  on it, or click to browse: each polygon placemark becomes an area, named
  as in the file, and the map zooms to them. Points and lines are left out
  and the status bar says how many. The Report tab's Load KML or KMZ works
  as before.

## v0.67.0 — 2026-11-07

- **3D view: Black background.** A tick box in the 3D view's bar sets the
  background to black and draws the wire sides in light grey. It switches
  without redrawing the model, and the choice is remembered in this browser.

## v0.66.0 — 2026-11-07

- **3D view: wire sides, so the model reads as a block cut out of the
  landscape.** Thin black lines run from the area's edge on the model down
  to the same outline on a flat base, with a vertical every 1/40 of the
  model's width. The base sits a quarter of the relief below the lowest
  point (at least 4% of the width, so flat ground still shows a slab), and
  stretches with Height ×. A new **Sides** tick box turns them off; the
  choice is remembered in this browser.

## v0.65.6 — 2026-11-05

- **No dot at the foot of map pins.** The pole alone marks the point.

## v0.65.5 — 2026-11-05

- **LiDAR: the default survey is one that has data over the area.** A
  survey's edge tiles reach well past where it was flown, so an area in
  Gisborne district near the Hawke's Bay boundary (Wharerata, for one)
  listed Hawke's Bay (2023-2024) first, as the newest, and loading it gave
  nothing. Each survey's LINZ capture area now sets how much of the area it
  covers: under 1% and it isn't listed, and one covering 90% or more comes
  before one that only reaches an edge. A survey reaching under 90% says
  roughly how much of the area has data.
- **LiDAR: a warning when a loaded survey has no data over an area.** If
  under 5% of an area has ground-model cells, the LiDAR tab says so, names
  the survey and suggests another on the list that covers it.

## v0.65.4 — 2026-11-05

- **Flags: rounded end, less see-through.** On the map and in 3D the
  flag's free end is a half circle instead of a forked notch, and the flags
  are at 80% opacity (were 50%). Names are dark charcoal, not black.

## v0.65.3 — 2026-11-05

- **Map pins: longer pole, smaller dot, see-through flag.** On the 2D map
  the pole is 48 px (was 28), the dot marking the exact point is half the
  size, and the flag is at 50% opacity, as in 3D.

## v0.65.2 — 2026-11-05

- **Plain white flags on thin white poles,** on the map and in 3D: the
  pole is a single white pixel, and the flag is white with black text,
  with no border, edge or shadow.

## v0.65.1 — 2026-11-05

- **Tidier point-of-interest pins on the map.** A small dot marks the exact
  point, a dark pole rises from it, and the name hangs from the top of the
  pole as a brown pennant with white text. The pole no longer runs past the
  bottom of the label, and a faint white edge keeps the pin clear over dark
  bush. The 3D flags are unchanged.

## v0.65.0 — 2026-11-05

- **Taller flag poles in 3D, sized to the area.** A point's flag now stands
  a tenth of the model's width above the ground (50 m over a 500 m area,
  200 m over 2 km), so flags sit clear above the land at any size. The
  pole keeps that length whatever the Height ×; the footer gives it in
  metres. It was a fixed 20 m, lost in larger areas.

## v0.64.1 — 2026-11-05

- **3D flags at 50% opacity,** so the model shows through them.

## v0.64.0 — 2026-11-05

- **Private reference layers.** Under the Reference layers in the Layers
  panel, + Add a private layer (file) takes a GeoJSON, KML or KMZ from this
  computer, such as client HCVF boundaries. occurd.'s layers.js (v7.50) keeps
  it in this browser only. It is listed and drawn like the other reference
  layers: popups, Analyse this area, Cut areas to this, the layer check and
  the 3D view's "As on the map". Each one has a remove link. Needs occurd.
  v7.50 or later; until that is on occurd.'s main site, test with
  `?occurd=https://occurd.rutherfordecology.co.nz/beta/`.
- **Never in Export for Louped.** A private layer that's on is listed as
  left out of the package, never written into it.

## v0.63.0 — 2026-11-05

- **Points of interest on the Report tab.** The Points of interest list
  and + Add point now also sit under 2 · Areas on the Report tab.
- **Points in the report export.** Export for report adds
  `points.geojson` and `points.kml` with the points inside the report's
  areas, and lists them in `summary.json`. Points elsewhere (other jobs
  kept in this browser) are left out, and the summary says how many.

## v0.62.0 — 2026-11-05

- **Export for Louped** on the Report tab, under Export for report. It
  saves a package (`<date>_<report>.louped.zip`) that Louped turns into a
  client map, where only the title and wording are added. The package
  holds the report's areas, the occurd. records with their coordinates,
  NZTCS status and GBIF DOI, and every vector layer that's on in the
  Layers panel: reference layers at full detail for the areas, and the
  tabs' own vector layers as drawn, each with its colours, legend and
  opacity, top of the map first. Image layers (index preview, change map,
  LiDAR, Earth Engine land cover) aren't in packages yet; the export lists
  them as left out.
- occurd. records now keep their coordinates, GBIF ID, taxonomy, date,
  precision and dataset when added to a report. Files added before this
  version don't have them: remove them and add them again before
  exporting for Louped.

## v0.61.0 — 2026-11-05

- **Points of interest.** Under Areas of interest, + Add point, then click
  the map to put down a named flag: a wetland, a fernbird heard, a patch of
  diverse forest. Names you've used before are offered as you type. Click a
  flag to rename or remove it, drag it to move it; the list in the sidebar
  zooms to each. Points are kept in this browser and show on every tab.
- **Flags in the 3D view.** Each point over the model stands as a flag on
  a line 20 m above the ground (or the surface, on Surface), stretched
  with Height ×. Flags keep one size on screen and show through hills, so
  a name is never hidden behind one.

## v0.60.0 — 2026-11-03

- **3D "As on the map" drapes the whole map.** Set the map up in 2D, then
  open the 3D view: Colours → As on the map now drapes every layer that's
  on in the Layers panel, in the panel's order and at its opacities, over
  the basemap, not just the LiDAR layer. Earth Engine layers and the
  basemap are fetched again as tiles and bent from the web map onto the
  LiDAR's NZTM grid (read at up to 1 pixel a LiDAR cell); geology, erosion,
  faults, landslides and the reference layers are redrawn from their
  shapes, with lines as thick as they look on the map. Contour layers are
  left to the 3D view's own Contours, which follow the model shown. The
  footer lists what was draped, and any layer whose server wouldn't let
  it be copied.

## v0.59.1 — 2026-11-03

- **3D Height × runs 0.5× to 2×,** in steps of 0.25, starting at 1× (true
  heights). It ran 1× to 5×, starting at 1.5×.

## v0.59.0 — 2026-11-03

- **Ground change.** With two or more surveys loaded (Compare surveys over
  time), a Ground change layer beside Height change: the latest ground
  model (DEM) less the earliest, cell by cell, on the same red–blue scale
  (red lower, blue higher). Shows slip scars and debris, eroded banks,
  silt, cuts and fill. Changes under 0.5 m either way are greyed as within
  the surveys' differences. A Ground change card gives, per area, the
  area lowered and raised by 0.5 m or more, the volume lost and gained
  (from those cells only) and the net, and the median shift, with a
  warning when that is 0.15 m or more, as the surveys are then probably
  offset. Clicking the map gives each survey's ground and the change.
  Also a Colours choice in the 3D view.
- Height change is now described as vegetation height on its button.

## v0.58.2 — 2026-11-03

- **Guard rails on the 3D view and contours,** so a big area or a fine
  interval can't freeze the page or blank the 3D view:
  - The 3D drape (photo or colours) is at most 4096 pixels a side and
    32 million in all across the areas (it was up to 8192 a side for
    photos, about 28 million for one 1 km area). A 1 km area's photo is
    now read at about 0.25 m instead of 0.2 m. Only the last photo read
    is kept per area, and it is no longer copied when contours are off.
  - Ground/Surface, Colours, Photo and Contours are locked while the
    model is being built, so clicks can't start builds on top of each
    other.
  - If the graphics card drops the 3D view, it says so and redraws when
    it can, instead of going blank. Any other error is shown in the
    view, not left half-drawn.
  - A contour interval that would give more than 200 lines over the
    loaded height range is greyed out in the Layers panel, with the
    reason on hover; a remembered one falls back to the automatic
    interval. Contours stop at 600,000 points on the map and in 3D
    (surface contours ring every tree), and say they stopped.

## v0.58.1 — 2026-11-03

- **Contours on or off in the 3D view, matching the model.** A Contours
  tick box in the 3D view's bar switches contours on the model off and on
  without leaving it (the Layers panel is behind the 3D window). On, they
  are the contours of the model shown: ground contours on Ground, surface
  contours on Surface, whether or not those layers are on in the Layers
  panel, at the interval set there. The browser remembers it.

## v0.58.0 — 2026-11-03

- **Aerial photos on the 3D view.** Colours → Aerial photo drapes a LINZ
  aerial photo over the 3D model, read straight from the open
  nz-imagery bucket (cloud-optimised GeoTIFFs in NZTM, on the same grid
  as the LiDAR, CC BY 4.0) and cut to the area. The survey flown nearest
  the LiDAR, among those covering the whole area, is picked first; a
  Photo menu lists every survey over the area, newest first, back to the
  1970s. Read at up to 5 pixels per LiDAR cell (0.2 m at 1 m), never
  finer than the photo; very big areas are read coarser.
- **Colour ramps on the 3D view.** Colours also offers height ramps:
  green, brown, white; purple to yellow; greens; blue to red, over the
  shown model (ground or surface), shaded by its hillshade.
- LiDAR and photo tiles share one reader for LINZ's sheet grid at any
  scale (1:500 to 1:10k).

## v0.57.0 — 2026-11-03

- **3D view of the LiDAR.** "View in 3D", under Load LiDAR once LiDAR is
  loaded, opens the loaded area as a 3D model to tilt and turn: drag to
  turn, right-drag to move, scroll to zoom. Ground or Surface model;
  heights can be exaggerated 1–5× (1.5× at first). It is coloured with the
  layer shown on the map (vegetation height, bare ground, surface,
  elevation or height change) and carries the contours that are on.
  Meshes are up to 700 points along the longer side, so big areas are
  shown coarser than the 1 m data. three.js (r147) loads only when the
  view is first opened.

## v0.56.0 — 2026-11-03

- **Surface contours.** A "Contours (surface)" layer on the LiDAR tab, off
  at first, traced from the surface model (DSM) the same way as the
  bare-ground contours, in light blue with every fifth line darker blue.
  It keeps what the ground model can leave out, such as a railway
  embankment over a large culvert, but also follows every tree crown and
  roof. Both contour layers share the one interval (Every (m) 0.5 … 100);
  surveys without a surface model don't list it.

## v0.55.0 — 2026-11-03

- **Pick the contour interval.** Under Contours in the Layers panel, one
  line of tick boxes, Every (m) ☐ 0.5 ☐ 1 ☐ 5 ☐ 20 ☐ 100, replaces
  the single "1 m contours" box; ticking one unticks the others, and with
  none ticked the interval is set by the height range as before. Every
  fifth line is orange. At 0.5 m the ground model is traced at 1 m blocks
  (up to a million, so about 1 km across) instead of 2 m, so drains,
  terraces and slip scarps show; best on open ground, as under bush fewer
  pulses reach the ground. A browser that had 1 m ticked keeps it.

## v0.54.1 — 2026-11-03

- **"1 m contours" is in the Layers panel,** under the Contours legend,
  instead of the LiDAR tab's left column. Rows in the panel can now carry
  tick boxes of their own.

## v0.54.0 — 2026-11-03

- **1 m contours.** A "1 m contours" tick box on the LiDAR tab, off by
  default, sets the contour interval to 1 m whatever the height range,
  with every fifth line (5 m) orange. Off, the interval is chosen from the
  height range as before. The browser remembers it.

## v0.53.1 — 2026-11-03

- **Contours start above the LiDAR layer.** A layer new since the Layers
  panel last saved its order now goes in at its default place (contours
  just above the LiDAR layer) instead of at the bottom of the stack.
  Drag it anywhere as before; the panel remembers.
- **Contours stand out from the bush.** Light yellow lines, with every
  fifth line orange and a little heavier, in place of browns that were
  lost against forest.

## v0.53.0 — 2026-11-03

- **Contours on the bare ground.** A "Contours (bare ground)" layer on the
  LiDAR tab, in the Layers panel once LiDAR is loaded, over whichever LiDAR
  view is shown. Traced from the LiDAR ground model (DEM, built from the
  ground returns under the vegetation), so the lines follow the ground, not
  the canopy. The DEM is averaged into blocks of at least 2 m and smoothed
  over 3 × 3 blocks first, so small bumps don't each get a ring; rings
  only a few blocks round are dropped. The interval is the smallest of 0.5,
  1, 2, 5, 10, 20, 25, 50 or 100 m that gives no more than about 30 lines
  over the loaded height range, and every fifth line is heavier; the legend
  gives both. New Zealand only, where LiDAR has been flown.

## v0.52.0 — 2026-10-30

- **One Layers panel.** The Layers panel on the right of the map (occurd.'s)
  and the Map layers box at the lower left are now one panel on the right,
  in three parts: the open tab's data layers (on Infrared with the
  condition-check spot types), the other tabs' layers (folded), and the
  reference layers (GDC plan layers, QEII covenants, NIWA catchments, LRIS
  layers), the same on every tab. Every row has the same eye, opacity
  slider and grip to drag it up or down among its own kind; reference
  outlines now draw above the data layers instead of underneath them. The
  chevron folds the panel to the side, as before.
- **One check.** "Check areas against layers", at the foot of the panel,
  replaces both Check land cover and the panel's Layer check: every area
  against the land cover layers and every reference layer. Results are on
  the Land cover tab, with the reference layers in their own card. Both
  CSVs are unchanged (`<area>_land_cover.csv`, `layer_check_<date>.csv`).
- **Cut an area by a layer.** ✂ on an area keeps only the part inside a
  layer, or only the part outside, as a new area named after both (the
  original stays): a WorldCover or Dynamic World class, canopy over a
  height, tree cover loss, surface water, a slope class, an elevation band,
  or a reference layer's shapes, from whichever tab. "Cut areas to this" in
  a reference-layer popup cuts each area to that one shape. LiDAR layers
  can't cut areas yet.
- The six Land cover layers are listed whenever there are areas, not only
  after a check; after a check, one that found nothing says so.
- Gone: Projects ▾ (its QEII layer was the same as the reference QEII
  covenants, and the Layers password is now entered in the panel), and
  occurd.'s Report maps button, which needed occurd.'s own panel
  and never worked in inferrd. (it stopped on a missing helper).
- Saved order, opacities, folded groups, spot-type ticks and the Layers key
  carry over. Needs occurd. v7.49's layers.js (headless mode).

## v0.51.3 — 2026-10-30

- **Monthly detail no longer fails in the current year.** With "Also fetch
  monthly detail" ticked and the end year set to this year, every run failed
  with "Image.unmask: If one image has no bands": the months still to come
  (and any month with no scene under the cloud limit) have no images, and
  counting clear views on an empty collection broke. Those months now count
  0 clear views and show as gaps.

## v0.51.2 — 2026-10-30

- **Change dates labelled From and To.** The two dates in "Change between
  two dates" were labelled Before and After, which read like range limits
  ("after 2020, before 2026") the wrong way round. They are now From (the
  earlier image) and To (the later one), and the status message, image
  counts, help text and README use the same words. The calculation is
  unchanged (To minus From); saved settings keep working.

## v0.50.0 — 2026-10-30

- **Species facts cite the GBIF download.** occurd. (v7.48 on) writes the
  GBIF download citation and DOI into its CSV exports when the records came
  from Big Data Mode. The Report tab reads it, uses it as the source of
  every species fact, lists it per file in `summary.json`
  (`gbif_citation`), and marks each occurd. file "DOI" or "no DOI". A file
  without a DOI gets a note in "What was gathered" that its records can't
  be cited.

## v0.49.0 — 2026-10-30

- **Report tab re-scoped to data only.** The writing, and every call on
  what the facts mean, now happen outside inferrd, so the brief, emails,
  writing settings and voice-sample sections are gone. The tab keeps the
  areas (KML or KMZ), the occurd. files and the fact sheet.
- **Export for report.** A zip named `<date>_<time>_<report>` holding
  `facts.csv` (the ticked facts only, keeping their IDs so a report can
  cite them), `summary.json` (version, areas and hectares, checks run,
  gathering notes, occurd. files, sources, whether the facts still match
  the areas), the areas as `areas.geojson` and `areas.kml`, and
  `map.png`, the areas outlined and labelled on Esri aerial imagery.
- The condition-check map image can now draw several labelled outlines
  (used by the Report export; no change to the condition export).

## v0.48.0 — 2026-10-30

- **New Report tab, stages 1 and 2 of the report maker.** A report holds
  the project brief (typed, pasted, or read from Word, PDF, text or email
  files), the clarifying emails (pasted, or .eml, Word, PDF or text files,
  sorted by date), its areas (from KML or KMZ files, one area per polygon
  placemark, or drawn), species records exported from occurd., writing
  settings (length, tone, reading level, who it's for) and samples of the
  author's own reports with notes on how they write. Reports are kept in
  this browser (IndexedDB), several at once; nothing on the tab is sent
  anywhere.
- **Fact sheet.** "Gather the facts" runs the Physical, Land cover and
  Climate checks on the report's areas (or reuses results already there),
  takes LiDAR from the LiDAR tab where loaded, and reads the occurd. files
  as exported, NZTCS statuses included (the report does no species
  matching of its own). The result is a numbered list of measured values,
  each with its source and no interpretation, grouped by area and section;
  any fact can be unticked, and the list downloads as CSV. What the facts
  mean is left to the author: asking about it is the next stage.
- Climate runs can now be waited on by other code (no change on the
  Climate tab).

## v0.47.0 — 2026-10-30

- **Map layers list, across every tab.** One list at the bottom left of
  the map, like layers in Photoshop: an eye and an opacity slider for
  each layer, and drag a row to move it up or down. It holds the
  Infrared index preview, change map and condition trend, the LiDAR
  layer, the Physical layers (geology, faults, mapped landslides,
  erosion susceptibility, LUC, slope, aspect, elevation) and the Land
  cover layers. Layers stay on the map when you change tab, so they can
  be combined; several can be on at once. A layer is only listed once it
  has something to show, and Land cover layers only when that check
  found something. Order, opacity and on/off are remembered in this
  browser. The separate opacity sliders and "Show on map" pickers on the
  Infrared, LiDAR, Physical and Land cover tabs are gone.

## v0.46.0 — 2026-10-30

- **New Land cover tab.** Checks each area against global Earth Engine
  layers: ESA WorldCover land cover (2021, 10 m), Dynamic World change
  from 2016 to last year (10 m), Hansen / UMD tree cover loss by year
  since 2001 (30 m), ETH canopy height (2020, 10 m), JRC Global Surface
  Water since 1984 (30 m), and MODIS burned area and FIRMS fire
  detections since 2001. Only findings that matter for the area are
  shown (tree loss over ~0.2 ha, a class moving 3 points or more, at
  least 5% of the area 3 m or taller, any water, any fire); what was
  checked and found nothing is listed in one line each, and all of it
  goes in the CSV. Each layer can also be shown on the map, clipped to
  the areas.

## v0.45.0 — 2026-10-30

- **New Climate tab.** ERA5-Land (ECMWF's land reanalysis, ~9 km, from
  1950) on Earth Engine, averaged over each area and 6 km around it. It
  gives the 1991–2020 normals (rainfall, mean temperature, warmest and
  coldest month, frost days, days of 25 °C or more, wet and heavy-rain
  days, growing degree-days), an average-year chart, each month of the
  chosen years against its normal with the rainfall of the 12 months to
  then, every year since 1950 with a Mann–Kendall trend, a year-by-year
  table and a CSV. NIWA (now Earth Sciences NZ) station data isn't used:
  DataHub needs its own registration and licence and has no open API.
- **New Physical tab.** Geology from GNS Science's 1:250 000 QMAP (2023)
  in New Zealand (units with rock type, age and description, mapped
  landslides, faults within 1 km and whether they are active), or
  Macrostrat elsewhere; MPI's Erosion Susceptibility Classification with
  Land Use Capability class, subclass and unit; terrain (elevation, LUC
  slope classes, aspect) from the Copernicus 30 m DEM; and SoilGrids soil
  properties to 1 m. Geology and erosion need no key; terrain and soil use
  Earth Engine. Map layers for each, a point popup and a CSV.
- **Forest type tab removed.** The global forest typology model wasn't
  accurate enough here to be worth showing.

## v0.44.0 — 2026-10-30

- **LiDAR: power lines and pylons are left out of vegetation height.** A
  cell is dropped when it stands over 10 m above the middle of the cells
  within ~3 m and fewer than a quarter of them come within 5 m of it:
  too narrow to be a tree crown. Emergent trees keep their tops, since
  their crowns are several metres wide, and the tip of a spiky crown that
  sits just above the rest of it is put back. The notes say how many
  cells were dropped, and clicking one shows "left out: power line or
  pylon" with its height. "Leave out power lines and pylons" under Layer
  (on by default) turns it off, without reloading. A very slim lone tree
  in the open, such as a young poplar about 3 m across, can be caught too.

## v0.43.1 — 2026-10-29

- The base colour (header, buttons, selection, rules) is now a warmer
  brown-orange, #693f1b, in place of #7a2e0a.

## v0.43.0 — 2026-10-29

- **Visual restyle to the Rutherford Ecology style guide.** inferrd.'s
  dark orange stays the working colour (header, buttons, selection,
  rules). Square corners throughout, no drop shadows, a white background,
  and thin rules in place of tinted boxes and cards. Secondary text is a
  darker grey so it reads more easily. Status messages now say "Error:" or
  "Warning:" instead of relying on colour. Map, chart and legend data
  colours (index ramps, condition and trend classes, LiDAR and forest-type
  ramps, area colours) are unchanged.

## v0.42.0 — 2026-10-29

- **New Forest type tab.** It shows Google and Nature Trace's global 10 m
  forest typology for 2020 (ForTy v1.0, CC BY 4.0) on Earth Engine, using
  the same access key as Infrared. The classes are primary,
  naturally regenerating, planted and plantation forest, tree crops and
  agroforestry, and other land. Each pixel takes its most likely class.
  The map can show the layer everywhere or only inside your areas, with
  an opacity slider and a legend.
- **"Summarise"** gives each drawn area's hectares and share of each
  class, with a stacked bar per area and the model's mean probability
  for each class. It also downloads as a CSV. Click the map on this tab
  for the probability of each class at a point.

## v0.41.0 — 2026-10-26

- **"↓ KML" on every area**, in both tabs, as in occurd.: downloads that
  area's boundary (all its parts and holes) as a KML named after it and
  the time. Works for drawn areas and for ones added from a covenant or
  layer feature, such as a catchment.

## v0.40.5 — 2026-10-26

- **Spread of heights goes past 40 m when the trees do.** The lumped
  "40+ m" bar is gone: every 1 m band is charted up to the tallest one
  with vegetation in it (up to 100 m, above which cells are dropped as
  noise).
- **The Emergents "everything taller than" slider** now runs up to the
  tallest tree in the loaded areas instead of a fixed 60 m.

## v0.40.4 — 2026-10-26

- **"Compare surveys over time" unticks itself** and greys out when only
  one survey covers the areas, and comes back when there are two or more.

## v0.40.3 — 2026-10-26

- **The spread-of-heights chart fits the vegetation.** Its axis now ends
  at the tallest 1 m band holding at least 0.05% of an area (at least
  5 bands), instead of always running to 40 m, so low scrub isn't squashed
  into the left edge. Tick spacing follows the span.

## v0.40.2 — 2026-10-26

- **Area outline colours that tell apart.** The palette had three reds and
  browns, so neighbouring areas often looked alike. Areas now go blue,
  gold, purple, vermilion, teal, magenta (chart lines too). Areas already
  drawn keep their colour until redrawn.

## v0.40.1 — 2026-10-26

- **Less text on screen.** Instruction boxes now just say to draw one or
  more areas; the access-key note, LiDAR layer descriptions, survey
  buttons (which only mention a missing surface model or partial cover),
  legends, chart title, messages and empty-results text are cut to what
  isn't obvious from the controls. The fuller explanations stay in About
  and the folded "Explanation" notes.

## v0.40.0 — 2026-10-26

- **LiDAR: several areas at once.** The LiDAR tab lists every drawn area
  (✕ to remove, click a name to zoom to it) and loads them all together,
  on one grid size so their figures compare. With two or more, the results
  show an "Areas compared" table (size, cover, ground, mean height, canopy
  top, tallest, over 5 m), the height classes as each area's share side by
  side, and each area's spread of heights as a line on one chart. Clicking
  the map gives the heights for the area under the click.
- **LiDAR: compare surveys over time.** Tick "Compare surveys over time"
  and pick 2 or 3 surveys: each area is read from every one on the same
  grid. A "Change from … to …" table gives mean height, canopy top and
  share over 5 m in the earliest and latest survey, and the area that
  dropped 5 m or more or grew 2 m or more. A new **Height change** layer
  maps latest less earliest (red where it dropped, blue where it grew;
  under 0.5 m either way grey), and "Show on map" picks which survey the
  other layers show. The point popup gives each survey's height and the
  change. Works with several areas too (each survey dashed differently).
- **"Leave out 0–1 m"** on the spread-of-heights chart: drops the ground
  and grass band, which otherwise flattens everything else, and shows the
  rest as a share of what's over 1 m.
- **Drawn rectangles become ordinary polygons**, so their corners can be
  dragged one at a time.
- **Draw to select: one click to drop the drawn shape.** After a shape
  picks up covenants or layer areas, a button under the message removes
  the shape and keeps what it picked up.

## v0.39.1 — 2026-10-26

- Covenants added by draw to select from the Layers panel are named
  "Covenant 5-04-184", as they are from the QEII layer, not just "5-04-184".

## v0.39.0 — 2026-10-26

- **Draw to select, as in occurd.** Drawing a shape (polygon or rectangle)
  now also adds, each as its own area:
  - every QEII covenant it overlaps, when the QEII layer is on;
  - every area of the ticked reference layers that lies within it (90% or
    more inside), when the Layers panel is open, at full detail. QEII
    covenants ticked there are included.
  Your drawn shape is kept, so remove it with ✕ if you only want the
  covenants. Up to 40 layer areas at once; a covenant on both the QEII
  layer and the Layers panel is added once. Works in both tabs.

## v0.38.3 — 2026-10-26

- **LiDAR results: height-class table and histogram side by side** in one
  row (they stack when the results pane is narrow), so the histogram no
  longer stretches across the whole pane with oversized labels.

## v0.38.2 — 2026-10-26

- **Gold instead of green for area outlines.** The green one (Areas 2,
  8, 14 …) disappeared against forest and the
  LiDAR vegetation-height colours. Its chart lines are gold too.
- **White edge under every area outline**, so the darker outlines (blue,
  purple, brown) show against forest too.

## v0.38.1 — 2026-10-26

- **Tallest** added to the LiDAR stats row: the single highest cell of
  vegetation height (cells over 100 m are still dropped as noise). Click
  the number to zoom to it and see its heights, since it can be a mast,
  wire or stray return as easily as an emergent tree.

## v0.38.0 — 2026-10-26

- **Zoom to 22** (was 19). Past 19 the satellite basemap is its zoom-19
  imagery enlarged, so it gets blurry; Earth Engine layers enlarge past 20.
- **Sharp LiDAR cells close up.** Small areas are drawn at up to 3 image
  pixels per 1 m cell, and from zoom 19 the image isn't smoothed, so each
  cell shows as a crisp square at its true slight tilt to the map.

## v0.37.0 — 2026-10-26

- **Colour choices for vegetation height** (LiDAR tab, under Layer):
  Greens, Viridis (purple to yellow), Rainbow (most contrast), Height
  classes (one colour per class, as in the table) and Emergents. The legend,
  the height-class swatches and the histogram follow the choice, and it's
  remembered on this device.
- **Emergents** paints everything over a cut-off height pink and the rest
  in muted greens, so trees standing above the canopy show up. The cut-off
  starts at the tallest 10% of the cover over 2 m; a slider sets your own
  height (2–60 m), which then holds for every area. The legend gives the
  area in pink and its share of the cover over 2 m.
- A tile read that comes back short is retried once instead of failing
  the whole load.
- Sliders (opacity, cloud %) show their track again.

## v0.36.1 — 2026-10-26

- **LiDAR tab: ✕ beside the area picker** removes that area (from the map
  and both tabs) along with its loaded LiDAR, so you can draw a new one
  without going back to the Infrared tab.

## v0.36.0 — 2026-10-26

- **New LiDAR tab.** The header now has two tabs, **Infrared** (everything
  so far) and **LiDAR**. The LiDAR tab uses LINZ's free 1 m elevation
  models for New Zealand, with no access key. Draw or pick an area and it
  lists the surveys that cover it, newest first, saying which ones have a
  surface model. For Tairāwhiti that's Gisborne 2018–2020, the
  Gabrielle river-flood flight (Feb–Mar 2023) and Gisborne 2023.
- **Vegetation height** is the surface model less the ground model
  (DSM − DEM) from the same survey. There are also hillshades of the bare
  ground and of the surface, and coloured elevation, with an opacity slider.
- **Results:** area, LiDAR cover, ground range, mean height, canopy top
  (95th percentile), share over 5 m, area in six height classes (with a
  CSV) and a histogram of heights. Click the map for the ground, surface
  and height at a point.
- Areas up to ~3 km across are read at 1 m; larger ones at 2–16 m.
  Drawn areas are shared between the tabs.

## v0.35.0 — 2026-10-19

From Area 1 (Tairāwhiti), where S1–S4 were dated 2019 and the big drops
next to them were missed.

- **False disturbances removed.** A CCDC break now counts only where the
  fitted line actually fell, by at least 0.05. S1–S4 had all "broken" on
  one run of odd Landsat images ending 26 December 2019 while their fitted
  lines rose (S1 0.545 → 0.611).
- **Falls CCDC missed are caught on Sentinel-2.** After each break CCDC is
  blind until it has refitted (1.33 years and 12 clear images, which can
  take years here), so S1's pixels fell ~0.35 in January 2023 with no
  break. Every 30 m pixel is now also checked on Sentinel-2's seasonally
  adjusted yearly values against the area median: a fall of 0.1 or more
  from one year to the next that is still at least half down the year
  after is a disturbance (recovering if the latest year has regained a
  quarter). These join the S and R spots, are dated on Sentinel-2 as
  before, and are marked in `spots.csv` (`detected_by`). Runs take longer.

## v0.34.0 — 2026-10-19

- **Disturbances (S and R) dated on Sentinel-2.** CCDC confirms a break
  only once the signal has stayed off its model, so a fall over a few
  months could break long after it began: on 5-05-112, S1 fell from about
  November 2025 to March 2026 but was dated August 2026. CCDC still
  decides which pixels are disturbed; each spot is now dated by the
  biggest fall in its own Sentinel-2 series (spot mean less the area or
  control median, ±45-day median smoothing) from 18 months before the
  break to 6 months after. The table, report, report images, Spots over
  time chart and `spots.csv` use these dates. Where a spot has too few
  clear images or no fall of 0.05, CCDC's dates are kept. New `spots.csv`
  columns: `dated_on`, `ccdc_break_from`, `ccdc_break_to`, `s2_fall`. One
  more Earth Engine request per run.
- **Index comparison chart:** a "Y-axis starts at 0" box, thinner lines
  and error bars, and smaller points.

## v0.33.0 — 2026-10-19

- **Break detection setting for disturbance (S) and recovering (R)
  spots.** Dead canopy trees seen on the ground were not being picked up.
  *Sensitive*, now the default, confirms a CCDC break on 4 clear images in
  a row at a 95% chi-square probability, not the published 6 at 99%, so
  smaller or patchier falls in the canopy signal break. *Standard* keeps
  the published settings. The report's Appendix A, the "possible recent
  change" count, the low-confidence flag and the export's metadata
  (`ccdc`, `break_detection`) follow whichever was used.

## v0.32.1 — 2026-10-17

From an outside review of the Riverside Road (WR63) PDF.

- **Retitled "Satellite vegetation change screening"**, with a line under
  At a glance that it screens the satellite vegetation signal, not
  ecological condition: it does not show what the vegetation is, whether it
  is indigenous, or whether the area's values are being kept.
- **Before, after and now for every disturbance.** Each disturbance spot
  now carries the change index's level on CCDC's fitted lines (trend part,
  no seasonal swing): the earlier line at the break, the new line at the
  break, and the new line at its latest image. They are in the report's
  tables ("Signal: before → after → now") and `spots.csv`
  (`index_before`, `index_after`, `index_now`). The recovery share is now
  (now − after) / (before − after) of those levels, so share and values
  always agree (on WR63: R1 0.68 → 0.43 → 0.63, 70%).
- **Recovery is worded as the signal, not the vegetation:** "the signal is
  about 70% back to its earlier level; that is not proof of what is
  growing back", with a note that different vegetation can give the same
  value.
- **30 m and 10 m in the main text:** Section 3 says disturbance is found
  at 30 m on Landsat and steady trends at 10 m on Sentinel-2, mapped onto
  the 30 m grid, and that neither shows single trees.
- Fixed: the recommendation named "the 1 disturbance and steady-decline
  spot" when there was no steady decline; it now names the spots and their
  kinds. Fixed: Appendix A printed "which gave p ≤ 0" when no pixel passed
  the false discovery rate test; it now says no pixel passed.

## v0.32.0 — 2026-10-17

**The condition check is rebuilt on published methods** at their
published settings, specified with references in
`docs/condition-check-methods.md`. Nothing is tuned to particular sites.
The home-made spot rules (area-relative spread tests, the best-split
canopy-decline rule and its thresholds tuned on Riverside Road) are gone.

- **Disturbance and recovery: CCDC** (Zhu & Woodcock 2014; Arévalo et al.
  2020) at Earth Engine's defaults, on every clear Landsat 8/9 image since
  April 2013 (NASA HLS L30 v2.0, view-angle normalised, 30 m, one image
  per day). A disturbance is a confirmed break in the period where NBR (or
  NDMI, a new setting) fell; it is recovering when the fitted line after
  the break rises, with the share regained. On 5-04-052 CCDC dated the
  cyclone damage to between 31 August and 13 December 2023 (2.6 ha) and
  July–October 2024 (1.3 ha), all recovering.
- **Possible recent change, not yet confirmed:** a departure at the end of
  the record that CCDC has not confirmed (fewer than six clear images) is
  given in hectares, never as a spot.
- **Steady decline or improvement:** Mann-Kendall and Theil-Sen on each
  10 m Sentinel-2 pixel's seasonally adjusted yearly values, with a
  Benjamini-Hochberg false discovery rate correction (the floor, the
  moisture veto and the dense-canopy gate are gone).
- **Spot kinds** keep their codes for the report workflow: `sudden_drop`
  (Disturbance), `dropped_recovered` (Disturbed, recovering), `slow_decline`
  (Steady decline), `gain` (Steady improvement). `canopy_decline` is
  retired. Spots are 30 m pixels (0.09 ha); a disturbance spot is one break
  year, dated by the window its pixels changed in (`date_before` to
  `date_after`, with `date_typical`, a new column).
- **Settings** are now the period, trend index, the index disturbance is
  measured on, the recent window and the smallest spot (default 0.27 ha).
  The spread slider, floors, "allow for area-wide change" and canopy
  settings are gone.
- **Control area:** analysed the same way and set beside the area (area of
  each kind, and its trend dashed on the chart), instead of supplying the
  spread the area was measured against.
- **Report and summary.json** describe the new methods with references,
  state that results are unvalidated until a validation sample is labelled,
  and add `validated`, `disturbed_by_year_ha`,
  `possible_recent_change_unconfirmed_ha` and the CCDC settings; the old
  rule settings are gone.
- **Validation sample** works on the 30 m grid, and its strata now come
  from the spot outlines painted onto the grid: `reduceToImage` had
  rasterised them too coarsely (8.97 ha of strata for 3.87 ha of spots on
  a 15 ha test), which inflated earlier samples' stratum areas.
- Tested: Sentinel-2 was meant to join Landsat in CCDC, adjusted with HLS's
  bandpass coefficients, but without HLS's view-angle correction (not in
  Earth Engine) it left a false step at the end of 2018: 162 pixels "broke"
  in 2019 on 5-04-185, against 4 with Landsat alone. So CCDC runs on
  Landsat, as published. Runs took 50–60 s for 15–105 ha.

## v0.31.2 — 2026-10-17

Fixes found on a small area in forest where one dieback patch (C1) was a
third of the area: its leaf water fell sharply in late 2021, but it was
dated "from 2024", and two other spots seemed to get wetter at that moment.

- **Canopy decline is measured against one yardstick.** Each split year's
  drop was compared with the spread of drops at that split, which an event
  covering much of the area widens, so the event's own year was the one it
  was least likely to pass. Every split now uses the typical (median)
  spread across splits. C1 grew from 3.4 to 5.5 ha.
- **Canopy decline is dated by its biggest drop.** Among the split years
  where a pixel passes, the one with the biggest drop in index units dates
  it (it was the biggest drop against the spread). C1 now reads "from 2022
  (2022–2023 against 2019–2021)".
- **Spots over time measures against the area's median**, as the spot
  tests do, not its mean. A big patch inside the area dragged the mean,
  making every other spot look as if it had suddenly gone up.

## v0.31.1 — 2026-10-17

- **Spots over time charts a spot on the index it was tested on.** Adding
  a spot switches the chart to that spot's test index: NDMI for canopy
  decline, the drop index (NBR by default) for a recent sudden drop, the
  trend index (EVI by default) otherwise. It can still be changed by hand,
  and a spot charted on another index says "tested on …" in red. A canopy
  decline spot charted on EVI showed its drop in a different year from its
  flag, which tested canopy moisture.

## v0.31.0 — 2026-10-17

- **Per-pixel yearly values allow for the season.** Each year was the
  median of that year's clear images, so for vegetation with a strong
  seasonal swing a year with more clear winter images came out lower
  although nothing had changed. On 5-04-185 that produced five "dropped and
  recovered" spots (2.3 ha) on 2020 against 2021: the spots' yearly median
  went 0.54 → 0.35 while 2020 had 15 winter and 15 summer images and 2021
  had 17 and 11, and nothing showed on the image-by-image chart. Now each
  month of each year is a median composite less the pixel's normal for
  that month (its median over the period), each year is the median of its
  months, and the pixel's average monthly normal is added back. Every
  month present counts the same and missing months don't matter. This is
  the per-pixel version of the whole-area adjustment and affects slow
  decline, gains, older sudden drops, dropped and recovered, canopy
  decline and the canopy trend map. The report's methods say so.
- Tested live with the same settings. On 5-04-185 the false "dropped and
  recovered" spots are gone and canopy decline went from 17 spots (6.04 ha)
  to 15 (3.25 ha). On 5-04-052 ("allow for area-wide change" unticked) the
  Gabrielle canopy decline is still found (5.2 ha, dated 2023). Runs took
  36–41 s, against 83 s before.

## v0.30.1 — 2026-10-17

- **Spots over time shows what each flag compared.** A row of bars per
  charted spot above the chart: hollow = the years before, solid = the
  years after (also shaded lightly behind the lines), dashed = the year a
  dropped-and-recovered spot had grown back by, or the whole period for
  slow decline and growth; a recent drop is the gap between the last clear
  image before and the first after. On 5-04-185 this showed five
  "dropped and recovered" spots flagged on 2020 against 2021, with nothing
  visible in 2021 on the chart.

## v0.30.0 — 2026-10-17

- **Condition check against a control area.** With two or more areas
  drawn, pick the area to check and a control (with exactly two, the other
  one is the control by default). Every typical value behind the spot
  tests (area medians and robust spreads, for recent drops, slow decline,
  dropped and recovered, and canopy decline) then comes from the control,
  so change shared with it cancels out and the spots show where the area
  differs from the control. "Allow for area-wide change" is always on with
  a control. Spots and the canopy trend map stay inside the checked area.
- The whole-area chart draws the control's trend as a dashed line with
  hollow yearly averages; the text gives the control's verdict, and Spots
  over time charts each spot against the control.
- The report names the control (methods and At a glance), and
  `summary.json` gains `control_area` and `measured_against`.
- The whole-area chart's key wraps onto more rows instead of running off
  a narrow pane.

## v0.29.0 — 2026-10-17

The condition check now shows a block-wide event such as Cyclone Gabrielle,
which it used to cancel out (found on covenant 5-04-052, flattened in
February 2023 but reported as "no clear trend" with almost no spots).

- **Whole-area drop.** Besides the trend test, the whole-area result looks
  for the biggest fall from an earlier year to a later one whose 95% bars
  don't overlap. "Whole area" then reads "dropped in 2023", the text gives
  both years' values and how much had grown back, and the PDF's At a glance
  and `summary.json` (`trend.biggest_drop`) say so. Mann-Kendall only finds
  steady trends, so a drop that partly recovers came out as "no clear
  trend".
- **Warning when area-wide change hides the damage.** If the whole area
  dropped (that test, or a median change across the area beyond its
  typical spread) while "allow for area-wide change" is ticked, the results
  say that shared change was cancelled out of the spots and to untick it.
  On 5-04-052, unticking it maps a 6.3 ha canopy-decline patch dated 2023.
- **"Y-axis starts at 0" on the whole-area chart**, as on the trend charts.
  It only extends the axis down to 0, never crops, and the report's copy
  follows it.
- **Layers panel can't be closed in inferrd.** Its ✕ is gone; a chevron on
  its left edge folds it to a strip at the right of the map and back
  (remembered). Projects ▾ → Layers brings a folded panel back out.
- **Spot-type ticks show in one place.** The sidebar copy under Run
  condition check is hidden while the Layers panel, which has the same
  ticks, is open.

## v0.28.2 — 2026-10-17

- **Smallest spot can be 0.01 ha (1 pixel).** A single flagged 10 m pixel
  then counts as a spot. The hint warns that this also lets through more
  cloud edges, shadows and odd pixels, and that a lone dead crown is
  usually split across several pixels and diluted by the live canopy
  around it, so it may still not be flagged.

## v0.28.1 — 2026-10-17

- **Area outlines stand out on the map.** The coloured outline is now 90%
  opaque instead of 45%, which all but vanished against canopy, with a
  1 px black line down its middle. The black line sits above spot and
  change layers, follows the shape while it is reshaped, and goes when the
  area is removed. Report images already drew their own dark-edged
  outline and are unchanged.
- **The Layers panel stays up.** Once this browser holds the Layers
  password, the panel opens with the page every time instead of waiting
  for Projects ▾ → Layers. ✕ closes it until the next load.

## v0.28.0 — 2026-10-17

Accuracy assessment for the condition check, so the spot rules can be
validated (Olofsson et al. 2014, *Remote Sensing of Environment* 148:42–57).

- **Validation sample.** A new card under the spots table draws a
  stratified random sample of 10 m pixels: one stratum per spot type plus
  `no_spot`, with the number of points per stratum adjustable (50 per spot
  type and 100 outside spots by default) and a recorded seed. Strata come
  from the reported spot polygons on the 10 m grid, and each stratum's
  mapped area is measured from the same grid. Downloads as CSV or GeoJSON
  with `point_id`, `stratum`, `lat`, `lon`, `stratum_area_ha` and empty
  `reference_label`, `reference_source` and `notes` columns. Points are
  shuffled, given neutral ids and shown on the map without their type, for
  blind labelling.
- **Load labelled validation sample…** under Run condition check reads the
  labelled CSV or GeoJSON back (no condition check needed) and shows the
  area-weighted error matrix, overall, user's and producer's accuracy and
  error-adjusted areas per type, each with a 95% interval, using the
  Olofsson et al. (2014) estimators. Results download as CSV. Blank,
  unsure and unrecognised labels are left out and reported.
- The estimator matches the `mapaccuracy` R package (Olofsson et al. 2013
  examples 1–2 and the 2014 paper's Table 8) to floating-point precision,
  including strata with one or no labelled points (where intervals are
  flagged as unreliable).

## v0.27.0 — 2026-10-17

Methods checked against the peer-reviewed literature, and fixed where they
fell short.

- **Cloud mask is now Google's Cloud Score+** (`cs_cdf` ≥ 0.6, Pasquarella
  et al. 2023) instead of the Scene Classification Layer, which misses much
  thin cloud and shadow and kept class 7 ("clouds, low probability /
  unclassified"). The SCL still drops no-data, saturated and snow pixels.
  Applies everywhere: trends, change map, change dating, condition check
  and report image chips.
- **"No significant trend" no longer reads as "stable".** It is reported as
  "not shown either way", since with ~8 yearly values Mann-Kendall has
  little power. Fewer than 5 years is flagged as unable to reach
  significance at all.
- **Mann-Kendall variance corrected for serial correlation** (Hamed & Rao
  1998), only ever widened. Checked against an independent scipy
  implementation.
- **Sen's slope divides by years elapsed**, so a year missing for cloud no
  longer distorts the trend mode's slope.
- **Canopy trend map uses a false discovery rate** (Benjamini–Hochberg,
  q = 0.05) instead of p < 0.05 per pixel, which flagged about one pixel
  in twenty in an unchanging forest. The cut-off used is in the PDF and
  `summary.json` (`canopy_trend.p_cutoff`).
- **Condition-check error bars allow for correlated images.** Each month is
  averaged first, and each year's 95% interval uses an effective sample
  size cut for month-to-month autocorrelation. `trend.csv` columns are now
  `months_used`, `effective_n`, `scenes` and `clear_looks`.
- **Clear looks per area.** Results, CSVs and the PDF add `n_clear`, the
  number of clear views the typical pixel of the area got; the
  low-quality-year warnings use it instead of the whole-tile scene count.
- **Years before 2019 flagged.** Level-2A was only produced worldwide from
  December 2018; year pickers now default to 2019.
- **Biggest-jump check compares like with like:** a yearly change is now
  judged against the typical change between deseasonalised yearly
  averages, not the scatter of single months.
- **"Severe" is now "strong"** on the change map and in exports, with a
  note that these are not burn-severity classes.

## v0.26.0 — 2026-10-16

- **Canopy trend: healthy forest growing well.** Every dense-canopy pixel
  gets its own Mann-Kendall test on its yearly values (EVI by default,
  with canopy moisture as a check), measured from zero rather than against
  the rest of the area, so a whole forest improving shows as improving.
  Pixels are improving steadily, stable, or declining steadily. A new
  "Canopy trend map" layer (off until ticked) shows them, the summary
  bar and the PDF give the shares ("62% improved steadily…"), and
  `summary.json` records them under `canopy_trend`.
- **G spots are now sustained growth:** touching steadily improving
  pixels, instead of patches that only gained more than the rest of the
  area.

## v0.25.1 — 2026-10-16

- **Clear-image test fixed** for the spots-over-time chart and the
  whole-area trend: an image's clear share is now measured against the
  clearest image of that spot or area. Counting pixels on a different grid
  meant some spots never looked fully clear, so they charted no images.

## v0.25.0 — 2026-10-16

- **Spots over time.** Click condition-check spots on the map, or tick
  Chart in the spot table, to follow them together on one chart: each
  spot's average minus the whole area's on every clear image (so season,
  weather and haze cancel), with a 6-month moving median. Lines keep their
  spot type's colour; spots of one type differ by dash pattern and are
  labelled at the line end. Choose EVI, NDVI, NBR or NDMI; remove a spot
  from its chip, or Clear.

## v0.24.2 — 2026-10-16

- **Area outlines wider and more see-through** (4 px at 45% opacity,
  lighter fill), so the canopy at the edge of an area stays visible.

## v0.24.1 — 2026-10-16

- **Condition summary on one line.** The whole-area and spot-count boxes
  above the chart stay in a single row at any width, in the legend's
  order, with the full text on hover.

## v0.24.0 — 2026-10-16

- **Spot types on and off.** Each condition check spot type (sudden drop,
  dropped and recovered, canopy decline, slow decline, gain) is its own
  map layer with a tick box, in the sidebar legend and in a new
  "Condition check" group at the top of the Layers panel, with counts
  and hectares. Unticked types are left out of Export for report: the
  map, tables, images, CSVs and PDF (whose sections renumber, and which
  says what was left out); `summary.json` lists them as
  `kinds_left_out`.
- **Layer groups fold.** The Gisborne District Council, QEII National
  Trust and Manaaki Whenua groups in the Layers panel (from occurd.'s
  layers.js) fold away with a chevron, remembered between visits.

## v0.23.2 — 2026-10-16

- **Condition check on big areas.** The check's four Earth Engine
  requests now run one after another instead of all at once, show which
  step they are on, and retry with a growing pause if Earth Engine says
  it is busy ("too many concurrent aggregations"). Area-wide medians are
  worked out at 20 m, coarser on very large areas.

## v0.23.1 — 2026-10-16

- **Deleting a block clears its condition check.** Removing the area
  (✕ in section 2) now removes its results panel and what Export for
  report would save, so the next block starts clean. Removing an area
  while a check is still running no longer leaves "Run condition check"
  switched off.

## v0.23.0 — 2026-10-16

- **Canopy decline spots cover the whole dieback patch.** A spot still has
  to start from pixels that pass the canopy decline test (default 2x the
  spread and 0.08), but now grows into touching pixels that pass a
  looser one (1.5x and 0.06). At Rangikohua Station Bush (WR39) this
  takes the flagged dieback from 1.1 ha to 3.1 ha, following the grey,
  leafless tawa crowns rather than only their strongest core, without
  flagging scattered weak pixels elsewhere. The check takes a little
  longer.

## v0.22.2 — 2026-10-16

- **Sharper, quieter condition chart.** Drawn at the size it is shown and
  at the screen's pixel density instead of stretched from 900 pixels, with
  smaller type, a lighter grid, wider margins and the key above the plot.
  The report export draws its own copy at a fixed, higher resolution.

## v0.22.1 — 2026-10-16

- **Explanations start closed.** Each "Explanation" in the sidebar is
  folded away until opened; one you open stays open next time.

## v0.22.0 — 2026-10-16

- **Canopy decline at any point in the period.** Instead of comparing the
  first years with the last two, each pixel's yearly canopy moisture
  (against the rest of the area) is split at every year in turn, up to
  four years before against the two after, and the biggest drop dates the
  decline. So it is not tied to one event: an older decline, or a future
  one, is found with its own start year. C spots report "from <year>",
  how much has been regained since, and are low confidence when only one
  year of data follows the drop. Whole-year values mean seasonal leaf
  fall of deciduous trees cancels out.

## v0.21.0 — 2026-10-16

- **Canopy decline spots (C).** A fifth spot type for canopy that is
  dying while still green: canopy moisture (NDMI, near-infrared against
  the shortwave infrared that leaf water absorbs) in the last two years
  of the period against the first years, in dense canopy only, measured
  against the rest of the area. It has its own, gentler tolerance
  (default 2x the typical spread and at least 0.08). Tuned on two
  dieback patches at Riverside Road (WR63) after Cyclone Gabrielle, which
  lost leaf water from early 2023 while greenness barely moved; it picks
  both up. Treat the defaults as provisional until checked on more sites.
- **Shortwave-infrared row in the spot images**, where well-watered
  canopy is green and drying or dead canopy olive to brown.

## v0.20.0 — 2026-10-16

- **Dropped-and-recovered spots (R).** The condition check now maps
  places whose vegetation fell sharply in one year and has since grown
  back by at least half, such as storm or slip damage regrowing after
  Cyclone Gabrielle. Before, only drops that were still down were
  flagged, so damage that recovered went unmapped. R spots are purple on
  the map, have their own table and images in the summary PDF, and carry
  the share regained (`recovered_share`) in `spots.csv`.

## v0.19.0 — 2026-10-16

- **Condition check trend adjusted for the time of year.** The whole-area
  chart now uses the area average on every clear image (with at least
  half the area clear), less the normal value for its calendar month, so
  spring growth, winter dips and a year that happened to get mostly winter
  images no longer move the yearly value. Each year is the average of its
  adjusted images with a 95% confidence interval, and the chart adds the
  single images as faint dots and a 12-month moving median. The old
  between-pixel SD moves to the tables, where it describes how varied the
  area is. `trend.csv` is rebuilt around the adjusted values and a new
  `images.csv` lists every image used.
- **"Allow for area-wide change" tick box** in the condition check. Off,
  sudden drops and slow decline are measured from zero instead of from
  what the area as a whole did, so a decline across most of the area is
  flagged too.

## v0.18.0 — 2026-10-16

- **Satellite images of each spot.** The condition export now includes
  Sentinel-2 images of the whole area (first year, lowest year, last year)
  and of each sudden-drop and slow-decline spot (before and after, plus
  the latest year for older drops), in natural colour and false-colour
  infrared, where healthy canopy shows bright red. They are saved in
  `spot-images/` and shown in a new Appendix B of the summary PDF. Up to
  12 spots; built from Earth Engine map tiles, so no extra permission.
- **File names start with the date and time.** The zip, its folder and
  the PDF are named `YYYY-MM-DD_HHMM_<block>`.
- **PDF title on one line**, shrinking a little if needed, or on two
  even lines when it is too long; PDF images are embedded as JPEG, so the
  file is a fraction of the size.

## v0.17.4 — 2026-10-16

- **Results summary PDF in the export.** "Export for report" adds
  `condition-summary.pdf`: At a glance, the map, the year-by-year chart,
  spot tables with GPS points and what to check, limitations, and a
  methods and settings appendix, in the condition report's structure and
  wording. It is marked as an automatic, unreviewed draft, not the issued
  report.

## v0.17.3 — 2026-10-16

- **Condition check chart: error bars, no trend line.** The whole-area
  chart shows each year's mean with ± 1 standard deviation across the
  area's pixels, and no fitted line, so a reader can judge the pattern
  (a dip and recovery, say) against the spread. "Declined" or "improved"
  now also needs the change over the period to be bigger than the typical
  error bar, not just a significant trend test. `trend.csv` gains an SD
  column; `summary.json` gains `change_vs_spread`.

## v0.17.2 — 2026-10-16

- **Report map from the aerial basemap.** The export's `map.png` is now
  drawn from the same Esri World Imagery tiles the app shows, with the
  area outline, labelled spots, a legend, scale bar, north arrow and
  imagery credit. It no longer needs Earth Engine's thumbnail permission,
  which the service account doesn't have.

## v0.17.1 — 2026-10-16

- **Condition check fixes from the first live runs.** Spots now come back
  (they were lost when fetched inside a dictionary, so every run reported
  none), and a long look-back no longer fails on images whose values
  differ in range.

## v0.17.0 — 2026-10-16

- **Condition check.** A third analysis type for one area, such as a
  covenant or PMA picked with "Analyse this area". It gives the whole
  area's trend (Mann-Kendall and Sen's slope on yearly composites) and
  traces spots inside it: sudden drops (recent ones from each clear image
  in a look-back window against the 180 days before; older ones from a
  single big step between two years), slow decline and gains (each
  pixel's change over the years against the area's typical spread). The
  tolerance is adjustable: smallest drop, spread multiple, how many clear
  images a drop must stay down for, and smallest spot.
- **Export for report.** Saves a zip for the report workflow: summary,
  trend and spot tables, spot outlines, the area, a labelled map and the
  trend chart.

## v0.16.0 — 2026-10-16

- **Analyse a covenant or plan area.** QEII covenant popups and reference
  layer popups (such as Gisborne's Protection Management Areas) have an
  "Analyse this area" button that adds the boundary as an area, named after
  the feature, ready for a trend or a change map. Reference-layer boundaries
  are fetched again at full detail, since the map shows a simplified
  outline. A covenant in several blocks becomes one area; the layer check
  lists each block separately.

## v0.15.0 — 2026-10-16

- **Measure tools.** Two buttons under the drawing tools measure a distance
  (draw a line; its length shows in m or km) or an area (draw a polygon;
  its area shows in ha or m², with the perimeter). Measurements stay on the
  map until clicked and never become analysis areas. The tool is occurd.'s
  `measure.js`, loaded live from occurd.'s site like the layers, so the two
  apps stay the same.

## v0.14.1 — 2026-10-16

- **Change map and "When did this change?" on Sentinel-2's own pixels.**
  The area's median change and spread, the hectare totals, the traced
  patch outline and the patch and surroundings values in the time series
  are now worked out on the Sentinel-2 tile's own 10 m grid (its UTM zone)
  instead of Earth Engine's default lat/long grid, which sat up to half a
  pixel off the real pixels. A traced outline now follows the coloured
  pixels exactly. The flagging rule itself is unchanged.
- **Patch re-traced from either side of the change.** Once the time series
  dates a change, the clicked patch is traced again from the clear images
  just before and just after it (same rule, same median and spread),
  because a change inside a wide "after" window is diluted and its patch
  comes out too small (in one case 12 pixels of an event covering 17). If
  that gives different pixels, the time series is redone for them and the
  description says which images it was traced from.

## v0.14.0 — 2026-10-16

- **Reference layers from occurd.** Projects ▾ → Layers (password, or your
  own LRIS API key) adds the same layers panel as occurd.: current land
  cover (LCDB v6), potential vegetation, the Vegetative Cover Map,
  threatened environments, PAN-NZ protected areas, QEII covenants and
  Gisborne District Council plan layers, plus a check of every drawn area
  against every layer with a CSV download.
- **Shared, not copied.** The module and its layer list load live from
  occurd.'s site, so a layer added to occurd. appears here too. Needs the
  matching occurd. change to `layers.js` (portable helpers and a
  `window.LAYERS_HOST` hook) to be deployed first.

## v0.13.0 — 2026-10-16

- **Choose what you want to see first.** A new section 3 asks whether you
  want a **trend over years** (graphs of the index year by year, with the
  trend tests) or **change between two dates** (a map of where vegetation
  increased or decreased). Section 4 then shows only that mode's settings,
  ending in its own button — Run analysis or Show change — so it's clear
  which one you're running. The cloud-cover limit is shared by both and
  sits at the top of section 4.
- Switching mode removes the other mode's map layers (the index preview or
  the change map). Results already in the results pane stay until you run
  something new. The last mode you used is remembered on this device.
- Show change is greyed out until you've unlocked and drawn an area, like
  Run analysis, instead of the whole section staying hidden.

## v0.12.0 — 2026-10-16

- **"When did this change?"** With the change map showing, click a flagged
  patch to date the change. The patch is traced with the same rule as the
  map, and every Sentinel-2 image of roughly the last two years in which the
  whole patch is clear gives one point: the patch mean against the median of
  its surroundings (a ring 30–150 m out, inside the area). The results pane
  charts patch, surroundings and their difference, and names the two clear
  images the change falls between — where the difference crosses the map's
  flag threshold and stays there for two or more images. Single-image dips
  that recover straight away are called out as likely cloud shadow or haze.
  The per-image series exports as CSV. Clicking outside a flagged patch
  inspects the 10 m around the point instead.

## v0.11.1 — 2026-10-16

- **Change map shows how big each change was.** Flagged pixels are shaded
  slight / moderate / severe (0.05–0.15, 0.15–0.3, over 0.3 index units
  from the area-wide change), with hectares per shade in the summary. The
  sensitivity slider still decides which pixels are flagged at all; the
  breaks are rough defaults, not calibrated thresholds.
- **Grey for pixels with no clear view** — cloud or shadow on every pass in
  one of the windows — so they no longer look like "no change", plus the
  hectares that couldn't be assessed.
- **Light grey for low confidence** — pixels backed by only one clear image
  on either date — and a note of how much of the flagged loss rests on a
  single image. Widening the window usually fixes it.

## v0.11.0 — 2026-10-16

- **Added "Change between two dates"** (sidebar section 4, shown once an
  area is drawn). Pick a before and after date and a window around each;
  inferrd. builds a cloud-masked median for each and maps the pixels whose
  index changed significantly — red for loss, optionally green for gain —
  with the flagged hectares and clear-image counts per area. NBR by default.
- **"Allow for area-wide change"** (on by default) measures each pixel
  against the area's own median change, so a season or drought that shifts
  every pixel together cancels out and only pixels that changed unlike the
  rest are flagged. A sensitivity slider sets how far out (1.5–6 × the
  area's robust spread, from the median absolute deviation); changes under
  0.05 are never flagged.

## v0.10.2 — 2026-10-16

- **Fixed the map preview (Show) failing since v0.10.0.** The service
  account's Earth Engine Resource Viewer role doesn't include
  `earthengine.maps.create`, which the preview tiles need (analyses only
  need `computations.create`, so they kept working). `worker/README.md` now
  says to grant that permission too.
- A failed preview now shows Earth Engine's actual error under the layer
  controls instead of only "1 of 1 layers failed to load".

## v0.10.1 — 2026-09-29

- **Changed the licence** from CC BY-NC to PolyForm Strict 1.0.0 for the
  code (free for non-commercial use; no redistribution or modified
  versions) and CC BY-NC-ND 4.0 for written content. Added a `LICENSE`
  file and updated the README and the About dialog to match.

## v0.10.0 — 2026-09-25

- **Replaced the Google sign-in with an access key.** The popup sign-in
  was awkward and, with the OAuth app in "Testing" mode, blocked anyone
  who wasn't a listed test user. Now you type an access key; a small
  Cloudflare Worker (`worker/`, "inferrd-auth") checks it and returns a
  short-lived, read-only Earth Engine token minted from a service account.
  The service-account private key lives only in the Worker as a secret.
  Tokens are renewed automatically before they expire, and there's an
  optional "Remember on this device". Keys can be added or revoked per
  person by editing one Worker secret.
- Removed the Google Identity Services script, the OAuth client ID, the
  popup watchdog and the "use your own Earth Engine account" wording.
- The Worker is deployed at `inferrd-auth.rutherfordecology.workers.dev`. Its service
  account needs only the project's Earth Engine roles (Resource Viewer + Service
  Usage Consumer) — no separate Earth Engine registration was required.
  Setup notes are in `worker/README.md`.

## v0.9.3 — 2026-09-19

- **Added a "Buy me a coffee" link**, matching Occurd: in the header next
  to the occurd. link (same gold), plus a line in the About dialog.

## v0.9.2 — 2026-09-19

- **Added an optional 12-month moving mean to the monthly chart.** A new
  "Overlay" selector on the monthly detail card chooses between the
  existing dashed trend line (still the default), a 12-month moving mean,
  or nothing. The moving mean is a centred 12-month window, so it
  averages out the seasonal wave and shows the slower change underneath.
  Months lost to cloud just mean fewer points in a window; a point needs
  at least 3 real months to be drawn, and the line breaks across gaps
  rather than bridging them.

## v0.9.1 — 2026-09-19

- **Added a statistical comparison between areas.** The multi-area view
  now has an "Are the areas different from each other?" table with one
  row per pair of areas, comparing them year by year over the years both
  have data for. "Level" is an exact Wilcoxon signed-rank test on the
  yearly differences (is one area consistently higher?); "Gap over time"
  is a Mann-Kendall test on the differences (is the gap widening or
  narrowing?). Exact rather than approximate because there are only
  about 5-10 paired years; at least 6 shared years are needed to reach
  p < 0.05. Yearly means are treated as independent, and with 3+ areas
  the extra pairs raise the false-positive risk — the on-screen note says
  so.

## v0.9.0 — 2026-09-19

- **Added the QEII covenant layer, behind a Projects dropdown**, matching
  Occurd: a key-gated "Projects" menu in the header (same key as Occurd)
  that shows QEII National Trust covenant boundaries on the map, with a
  popup per covenant (number, type, area, registered date, TA, region).
  The boundaries are fetched live from QEII's public ArcGIS service for
  the current map view and refresh as you pan and zoom — no covenant data
  is stored in inferrd. Covenants sit under the drawn areas and index
  tiles, and stop intercepting clicks while you're drawing a shape. Once
  unlocked, choosing QEII again toggles the layer on and off.

## v0.8.8 — 2026-09-19

- **The explanatory text in the left column can now be minimised.** Each
  hint and the note at the bottom of the sidebar has a small chevron
  toggle ("Explanation") above it that collapses or expands it. Your
  choice is remembered between visits.

## v0.8.7 — 2026-09-19

- **The index in use is now named in the chart title**, e.g. "Vegetation
  index over time (EVI) — comparing 2 areas", on both the single-area and
  multi-area charts.
- **Added a "Y-axis starts at 0" option to the multi-area comparison
  charts** (yearly and monthly). It previously existed only on the
  single-area chart. It extends the axis down to 0 and never crops data.

## v0.8.6 — 2026-09-19

- **"This area's range" now uses one shared range across all drawn
  areas.** Each area used to be stretched to its own 2nd–98th percentile,
  so with two areas the same colour meant different values and they
  couldn't be compared. The percentiles are now taken over all areas
  together and applied to every tile, and the legend shows those shared
  min/max values whenever more than one area is drawn. With a single area
  it behaves as before.

## v0.8.5 — 2026-09-19

- **The index button being previewed on the map now gets a black
  border.** The preview only ever shows one index (the first selected),
  which wasn't obvious when several were active. The border appears while
  the preview is visible and clears on Hide.

## v0.8.4 — 2026-09-19

- **Fixed the map preview showing the old year after changing the year.**
  Since v0.8.3 made Hide keep the tiles loaded, changing the year and
  pressing Show just un-faded the previous year's tiles. Changing the
  year, season months, cloud threshold or index now reloads a visible
  layer straight away, and drops a hidden one so Show fetches fresh tiles.

## v0.8.3 — 2026-09-19

- **Added an opacity slider to the map preview, and Hide no longer
  discards the layer.** Hide used to remove the tiles, so Show had to
  fetch them from Earth Engine again. It now just makes them transparent
  (tiles stay loaded), and Show brings them back instantly. The slider
  fades the index layer over the aerial imagery; dragging it while the
  layer is hidden brings it back. Changing scale mode or drawing/removing
  an area still reloads the layer, as before.

## v0.8.2 — 2026-09-19

- **Removing an area now removes it from the results too.** Previously
  deleting an area from the list left its line, table row and stats on
  screen. Multi-area results now drop that area from the chart, legend
  and tables (and collapse to the single-area view when one is left);
  single-area and multi-index results for the removed area are cleared.
  Uses the data already fetched, so no new Earth Engine call.

## v0.8.1 — 2026-09-18

- **Moved "Preview index on map" below the Index picker**, instead of
  above it. It always showed the first selected index's tiles, but sat
  in "2 · Areas of interest" — above the Index buttons in "3 · Analysis
  settings" — so there was no way to tell which index you were looking
  at without scrolling down first. Now it's the next thing after the
  Index field in the same section, and its hint spells out that it
  follows whichever button is selected first. Purely a reorder — no
  behaviour change.

## v0.8.0 — 2026-09-18

- **Added multi-index comparison for a single area.** The index buttons
  are now multi-select (at least one stays active) instead of an
  exclusive toggle. Drawing exactly one area and selecting 2+ indices
  now overlays them as separate coloured lines on one chart — same
  treatment as the existing multi-area comparison view (per-series
  trend/Sen's-slope/biggest-change, its own summary table, CSV export),
  just keyed by index instead of by area. Selecting multiple indices
  with multiple areas drawn falls back to the first selected index for
  the area comparison (an area×index grid of lines would get messy
  fast) — the status line says so when it happens.
- `yearStatsFeature`/`monthStatsFeature` now tag each result with `idx`
  so multi-index queries (one Earth Engine sub-query per index, same
  cost scaling as the existing monthly-detail option) can be split back
  out client-side.
- Each index now has a fixed colour (`INDEX_COLORS`) so its line means
  the same thing on every chart, rather than depending on selection
  order.
- The map preview always shows one index's tiles at a time — with
  multiple indices selected, it now shows the first and says so in the
  legend ("1 of N selected") instead of silently picking one.

## v0.7.1 — 2026-09-18

- Added a brief hover tooltip (native `title` attribute, matching the
  pattern already used for the resize handle and area-remove icon) to
  each of the four index buttons, spelling out what the code stands for
  and what it's for — EVI/NDVI/NBR/NDMI aren't self-explanatory at a
  glance.

## v0.7.0 — 2026-09-18

- **Added NBR and NDMI as selectable indices**, alongside EVI/NDVI. Both
  come from the same Sentinel-2 scene at no extra query cost — `addIndices`
  now also computes NBR (NIR vs. SWIR2, band 12 — the standard fire/clearance
  signature) and NDMI (NIR vs. SWIR1, band 11 — canopy moisture, tends to
  respond to drought stress before greenness does). The whole stats/trend
  pipeline (`yearStatsFeature`, `monthStatsFeature`, `buildYearComposite`)
  was already generic over `indexName`, so no changes were needed there —
  this was purely a matter of computing the extra bands and exposing them
  as buttons.
- The map-preview "fixed" colour scale used one shared `0.2–0.95` range for
  every index. That range assumes a healthy-canopy EVI/NDVI value and
  doesn't fit NBR/NDMI, which sit closer to zero and swing negative under
  burn/stress — replaced with `INDEX_RANGES`/`visParamsFor()`, keyed per
  index (NBR/NDMI use `-0.2–0.6`), so each index's fixed-scale legend and
  tile colours are meaningful rather than borrowing EVI's range.
- Updated the About modal and README with a short explanation of what each
  of the four indices measures and why NBR/NDMI were added.

## v0.6.2 — 2026-09-18

- Restyled the header byline to match the "by **Rutherford** *ecology*"
  treatment already used in Occurd's welcome modal — bold "Rutherford",
  light italic lowercase "ecology" — instead of one flat 45%-opacity
  string. Same burnt-orange header, no colour change.

## v0.6.1 — 2026-09-18

- **Added error bars to the multi-area comparison chart.** `renderChart`
  (single area) always drew ±1σ error bars, but `renderComparisonChart`
  never did — a gap between the two functions, not a shared bug. Each
  series now gets bars in its own colour at reduced opacity, drawn
  under the line/points so the trend stays legible with several areas
  on screen. The y-axis range now accounts for the bars' extent too,
  so they don't get clipped.
- Shrunk the comparison chart's aspect ratio (`240` → `180` logical
  height) — it's an SVG that fills its container width, so this makes
  it noticeably more compact without needing a fixed pixel size.

## v0.6.0 — 2026-09-18

- **Added a second colour-scale mode for the map preview.** "Standard
  scale" keeps the shared `0.2–0.95` range from v0.5.1, so a colour
  means the same index value on every tile — comparable across areas
  and years. The new "This area's range" mode stretches each tile to
  its own 2nd–98th percentile instead, computed via `reduceRegion` per
  area/year before requesting the tile, so subtle variation *within* one
  polygon shows up even when the whole polygon sits in a narrow band
  (e.g. all healthy canopy). Toggle lives under "Preview index on map";
  switching it re-renders any layers currently shown. Falls back to the
  standard range if an area's spread is too small to stretch (flat/no
  data), and the legend shows the actual computed min/max when exactly
  one area is on screen.

## v0.5.2 — 2026-09-18

- **Fixed the index tile layer disappearing when zoomed in close.** It
  was created without a `maxZoom`, so Leaflet applied its default cap of
  18 and stopped rendering the EE tiles past that zoom level, while the
  base aerial imagery (explicitly capped at 19) kept going — leaving the
  colour overlay blank up close but visible again once you zoomed back
  out. Raised to 20; Earth Engine's tile service renders on demand per
  request rather than from a fixed pyramid, so there's no native-res
  ceiling to respect here.

## v0.5.1 — 2026-09-18

- **Tightened the map preview colour scale.** `INDEX_VIS_PARAMS` was
  fixed at `-0.2–0.8`, but real EVI/NDVI values over vegetation rarely
  go negative and mostly cluster in the upper half of that range — so
  most tiles rendered as a wash of similar greens, with the red-yellow
  half of the ramp never touched. Narrowed to `0.2–0.95` so subtle
  differences between tiles actually show up as distinct colours.

## v0.5.0 — 2026-09-18

- **Monthly detail now works across multiple areas.** Lifted the
  single-area restriction from v0.4.0 — with 2+ areas and monthly detail
  on, the comparison view gains its own seasonal chart (one line per
  area) and each area's natural-variability baseline appears in the
  per-area summary table, computed independently rather than pooled.
  Cost scales with areas × years × 12, so it's the slowest combination
  available, but that trade-off is now available rather than blocked.
- **Fixed a real colour-collision bug.** Area colours were assigned from
  `areas.length` (the array's current size), which shrinks when an area
  is removed — draw two areas, remove the first, draw a third, and the
  new one could get handed a colour already in use by a survivor (found
  via a real comparison where both areas rendered identically blue).
  Colours are now keyed off each area's permanent id instead, which
  never gets reused or reassigned.
- Added a "this is built for vegetation, not water" caveat to the About
  modal — EVI/NDVI over water measures turbidity/sediment/chlorophyll,
  not anything the tool's dieback/drought/pest/clearance interpretation
  was built to explain, and the cloud mask deliberately keeps water
  pixels rather than excluding them.

## v0.4.2 — 2026-09-18

- Made it visible, not just a hover tooltip, when "monthly detail" is
  disabled because more than one area is drawn (v0.4.0 restricted it to
  single-area use, since it multiplies Earth Engine cost per extra area).
  Previously this only showed as a greyed-out checkbox with a title
  attribute — easy to miss, and looked exactly like "ticking it doesn't
  do anything" rather than "it's currently unavailable, here's why."

## v0.4.1 — 2026-09-18

- **Map preview of the actual EVI/NDVI composite**, not just summary
  statistics. New "Preview index on map" control (year picker + Show/Hide)
  in the areas sidebar section — renders the same composite the stats
  query reduces, as a coloured tile layer clipped to each area, with a
  legend. Independent of "Run analysis": Earth Engine's `getMapId()` just
  registers a tile-serving endpoint (tiles are then fetched on demand as
  you pan/zoom), so it's a separate, lightweight request rather than the
  reduceRegion stats query. Works for all currently-drawn areas at once
  (each clipped to its own footprint); auto-hides if the drawn areas
  change, so a stale layer is never left showing.

## v0.4.0 — 2026-09-18

- **Multiple areas, compared on one graph.** Draw as many polygons as you
  want (each gets a name — editable inline — and a colour, shown in a
  sidebar list matching Occurd's own multi-item list style). With one
  area, the full single-area view (metrics, interpretation, monthly
  detail) works exactly as before. With two or more, results switch to a
  comparison view instead: one overlaid chart with a legend, plus a
  per-area summary table (trend, Mann-Kendall p, Sen's slope, biggest
  single-year change — computed independently per area, not pooled).
  Monthly detail and the deseasonalized natural-variability baseline stay
  single-area only, since they'd multiply cost per extra area.
- The polygon edit tool (reshape) now keeps each area's stored geometry
  in sync when dragged/reshaped, not just at first draw.
- Default start year is now 2017 (matching the corrected Sentinel-2
  Level-2A data-availability floor from the previous release).

## v0.3.5 — 2026-09-18

- Monthly chart x-axis now shows a small tick for every calendar month
  in range, plus a taller, bolder tick and label at each January — the
  monthly rhythm is visible at a glance while the year stays the primary
  reference point, instead of only labelling January with no month ticks
  at all.

## v0.3.4 — 2026-09-18

- Added an OLS linear trend line (dashed) to the monthly detail chart, so
  the overall direction is visible at a glance alongside the seasonal
  wave. Noisier than the annual Sen's-slope trend by nature — it doesn't
  account for seasonality — so it's a visual cue, not a replacement for
  the main trend analysis.

## v0.3.3 — 2026-09-18

- **v0.3.1's fix for the missing-stdDev-key crash didn't actually work** —
  the same `Dictionary does not contain key` error recurred live, this
  time for EVI. `.get(key, null)` turned out not to reliably suppress the
  error (the EE JS client likely drops a literal `null` default rather
  than passing it through). Replaced with `ee.Algorithms.If(dict.contains(key),
  dict.get(key), MISSING_SENTINEL)`, which has unambiguous, well-defined
  server-side semantics instead of relying on an optional-parameter
  behavior that didn't hold up. The sentinel value is converted back to a
  real `null` client-side once results return.

## v0.3.2 — 2026-09-18

- **Added a "Y-axis starts at 0" toggle** for both the annual and monthly
  charts — off by default (auto-scaled to the data, which shows subtle
  change more clearly), on shows the change in the context of the index's
  full range. Toggling re-draws from the already-fetched data, no new
  Earth Engine call.
- **Corrected a factual error**: the app and README claimed Sentinel-2
  data goes back to "mid-2015" — true for raw Level-1C data, but this
  tool deliberately uses Level-2A surface reflectance
  (`COPERNICUS/S2_SR_HARMONIZED`), which actually only starts **28 March
  2017**. Fixed the claim everywhere it appeared, and moved the year
  selectors' floor from 2016 to 2017 (2018 is the first fully-complete
  calendar year, since 2017 is missing Jan-Mar).

## v0.3.1 — 2026-09-18

- **Fixed a real crash from live testing**: `Dictionary.get: Dictionary
  does not contain key: 'NDVI_stdDev'`. When a year or month has too few
  valid pixels to compute a standard deviation, Earth Engine omits that
  key from its result dictionary entirely rather than returning null —
  `.get()` without a fallback throws a hard server-side error that killed
  the *entire* batched request (all years/months), not just that one data
  point. Fixed with `.get(key, null)`, which the rest of the pipeline
  already handled gracefully (same as a genuinely missing year). First
  bug actually found via a real Earth Engine call — sign-in and the
  overall query pipeline are confirmed working now that this surfaced.

## v0.3.0 — 2026-09-18

- **Monthly detail (opt-in).** New checkbox fetches one composite per
  calendar month instead of one per year (~12x more sub-queries, so it's
  slower — off by default). From it: a monthly chart showing the actual
  seasonal wave, and a real, location-specific "natural variability"
  baseline — the spread of each month's deviation from its own calendar
  month's average (deseasonalized anomalies), not a generic textbook
  number. Answers "how stable is vegetation normally here" from the same
  satellite record, not an assumption.
- The "biggest single-year change" call-out now prefers this baseline
  when available (reported as "N× typical natural variability") instead
  of the cruder same-year spatial-std fallback used before.
- **Resizable, adjustable results pane.** The map/results split is now a
  draggable divider instead of a fixed 52vh — starts map-heavy (nothing
  to show in results yet) and automatically expands to reveal the report
  once an analysis actually completes. Drag it yourself anytime.

## v0.2.3 — 2026-09-18

- **Fixed a misleading "no trend" case.** Real test data showed a cyclone-
  damaged area (sharp drop, partial recovery over the next couple of
  years) reported as "no statistically significant trend" — technically
  correct (Mann-Kendall/Sen's slope only test for a *monotonic* trend, and
  a disturbance-then-recovery pattern isn't one) but the old wording
  ("effectively stable") was actively misleading for a series like that.
  Added a separate "biggest single-year change" statistic, always
  computed and shown as its own metric card; when it accounts for most of
  the series' total spread, the interpretation text now calls it out
  explicitly instead of saying "stable". Documented the same limitation
  in the About modal.
- Documented spatial resolution (10m, from the native NIR/Red/Blue bands;
  cloud masking comes from the coarser 20m Scene Classification Layer,
  resampled to align) in the About modal.

## v0.2.2 — 2026-09-18

- **Switched the Earth Engine JS library CDN.** v0.2.1's fix (using
  `authenticateViaPopup`) was correct in principle, but the library build
  Google's own docs still point to (`ajax.googleapis.com/.../0.1.365/...`)
  turned out to be stale and doesn't actually contain the Google-Identity-
  Services-based implementation — calling it threw the old `gapi.auth2`
  error `idpiframe_initialization_failed`. Switched to
  `cdn.jsdelivr.net/npm/@google/earthengine@1.7.43/build/browser.min.js`
  (the current published package), which does contain the GIS-based code.
  Confirmed in live testing: Google Identity Services now generates a
  fully correct OAuth URL (right client ID, scope, and origin) — the only
  remaining error was GIS's own "popup blocked" detection, most likely
  specific to the automated browser session used to test this rather than
  a real bug. Needs a real human click to fully confirm.

## v0.2.1 — 2026-09-18

- **Fixed the sign-in hang.** Root cause found via live debugging plus
  checking Earth Engine's actual current source: `ee.data.authenticateViaOauth`
  is built on Google's `gapi.auth2` library, which Google archived on
  18 April 2026 — it no longer reliably calls back at all, silently, which
  is exactly the "hangs forever, no popup, no password prompt" behaviour
  reported. Rewired the sign-in button to call `ee.data.authenticateViaPopup()`
  instead, which Earth Engine has already migrated to Google Identity
  Services (`google.accounts.oauth2`) under the hood — added the GIS
  script tag (`accounts.google.com/gsi/client`) the page needs for it.
  `authenticateViaOauth` is still called once on page load (fire-and-forget,
  to configure the client ID/scopes and opportunistically try a silent
  sign-in) but nothing depends on its callbacks firing anymore.

## v0.2.0 — 2026-09-18

- **No longer QEII/covenant-specific** — generalized all UI copy, the About
  modal, and README to "any area, anywhere". QEII covenants remain one use
  case (the original motivation) but aren't baked into the tool or its
  language anymore
- **Added a season window** (month range that repeats every year, e.g.
  Nov–Feb) so composites can be restricted to the same months across years
  instead of always using the full calendar year — avoids comparing a
  summer-heavy year's data against a winter-heavy one. Defaults to the full
  year (Jan–Dec), matching prior behaviour, with wrap-around support for
  windows that cross the year boundary
- Added explicit cloud-threshold guidance (20% or below recommended) and an
  explanation of Sentinel-2's ~5-day revisit rate vs. actual cloud-free
  frequency, both inline and in the About modal
- Clarified that every request is a small server-side summary-statistics
  query (mean/std/image-count), not a bulk data download — sets realistic
  timing expectations (seconds to ~a minute) instead of implying an
  async/email-delivery flow is needed
- **Sign-in debugging**: real-world testing found the "Sign in with Google"
  button could hang indefinitely with no popup, no password prompt, and no
  error — a silent failure mode. Added console logging at every stage of
  the OAuth/`ee.initialize` flow and a 15-second watchdog that re-enables
  the button with a specific, actionable message (checks for a
  browser-blocked popup) instead of hanging forever. Root cause is not yet
  confirmed — next real attempt should reveal which stage it's stuck at

## v0.1.2 — 2026-09-18

- Set `CLIENT_ID` — OAuth 2.0 Web application client created in the
  `inferrd-508920` Cloud project, authorized for `http://localhost:7899`
  and `https://rutherfordecology.github.io`. Sign-in is wired up and
  ready to test end-to-end.

## v0.1.1 — 2026-09-18

- Filled in `EE_PROJECT` with the real Earth-Engine-enabled Cloud Project
  (`inferrd-508920`). `CLIENT_ID` (OAuth) still needs to be set before
  sign-in will work — see README.md

## v0.1.0 — 2026-09-18

- Initial build: ported `inferrd.py` (Python/geemap notebook script) into a
  self-contained static web app — Leaflet + Leaflet.draw polygon tool on an
  Esri World Imagery basemap, client-side Earth Engine sign-in (no backend),
  Sentinel-2 SCL cloud masking, annual EVI/NDVI composite + trend analysis
  (OLS slope, Mann-Kendall test, Sen's slope — hand-rolled in vanilla JS)
- Switched default vegetation index to EVI (closed-canopy forest resists
  saturation better than NDVI); NDVI kept as a toggle
- Styled to match the Occurd family design system, in a dark burnt-orange
  palette
- Not yet run against live Earth Engine data — needs a registered OAuth
  Client ID and Cloud Project first (see README.md)
