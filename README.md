# Label-Reviewer
A Windows tool for reviewing Sentinel-1 SAR GeoTIFFs and editing oil spill candidate polygons in Shapefiles, with brush and eraser tools, area filtering, and review progress tracking.
# Sentinel-1 Oil Spill Reviewer

A local Windows tool for reviewing Sentinel-1 VV GeoTIFFs alongside model-generated polygon Shapefiles. The map shows candidate outlines over the SAR image and lets a reviewer correct them before saving.

Developed with assistance from OpenAI’s ChatGPT.

## Quick start on Windows x64

1. Download **Sentinel1OilSpillReviewer_Windows_x64.zip** from the repository’s **Releases** page and extract it.
2. Double-click **Sentinel1OilSpillReviewer.exe**. Keep its **_internal** folder beside it. The portable bundle includes Python and its geospatial dependencies.
3. Choose the folder containing your data and click **启动审核** (Start review). The application opens the review page in your default browser and runs on the local computer. Keep the launcher open during editing. The launcher selects an available local port.
4. Put new data under the chosen folder and click **刷新目录** (Rescan). The reviewer finds pairs in subfolders by matching base names, such as **scene.tif** and **scene.shp**.

Use a georeferenced **.tif** or **.tiff** and a 2D Polygon Shapefile. Keep the Shapefile’s **.shx**, **.dbf**, and **.prj** next to it, along with its **.cpg** when available. Each base name should identify one raster and one Shapefile across the workspace.

## Review workflow

| Control | What it does |
| --- | --- |
| **拉伸** (Stretch) | Choose the full scene or the current viewport. Enter lower and upper percentiles, such as P2 and P98. Current-viewport stretch recalculates when you pan or zoom. The displayed value range comes from valid source pixels sampled at screen scale. |
| **线宽** (Line width) | Set the candidate outline thickness in screen pixels. Toggle **候选边界** to see the image by itself. |
| **按面积选择** (Select by area) | Enter a threshold in km² and select all candidates strictly below it across the current scene. Area uses the WGS84 ellipsoid, accounts for holes and multipart polygons, and includes unsaved edits. |
| **框选** (Box select) | Drag a rectangle to select polygons that intersect it. Hold Shift to add to the selection. Use the middle mouse button to pan in this mode. |
| **删除选中面** (Delete selected) | Remove the selected polygons as one undoable action. |
| **新增面 / 编辑顶点** (Add / Edit vertices) | Draw a new polygon, or move and insert vertices on a selected polygon. |
| **画笔 / 橡皮擦** (Brush / Eraser) | Paint new polygons or trim intersected candidates by clicking or dragging. Radius is shared by both tools and measured in original raster pixels (1–512). Overlapping brush strokes merge. Erasing can leave holes or split a feature into multiple parts. Each stroke can be undone before saving. |
| **覆盖保存并完成** (Save in place and finish) | Update the paired SHP, SHX and DBF, back up the original components, and advance to the next scene. Click **确认完成** (Finish review) if no edits are needed. |

The review queue skips completed pairs across restarts. A changed raster or Shapefile with the same name returns to the queue. The app stores progress, statistics, and backups in the data folder’s **.review-data** directory. It also recognizes an existing **S1_Review/.review-data** directory for continuity with the original reviewer. Keep that directory with the workspace when moving it.

## Activity

The greeting follows local time. Open **活动记录** (Activity) to see the last 26 weeks, total scene reviews, checked candidates, saved manual additions, and active review days. Hover over or select a date to read its counts. A completed review contributes the original candidate count and successfully saved manual additions. A revised scene reviewed again contributes another review. Historical completions from the original reviewer contribute to the scene total. Polygon and daily activity counts start with this version.

## Run from source or rebuild

Use 64-bit Python 3.12 on Windows. In PowerShell, from this directory:

    py -3.12 -m venv .venv
    .\.venv\Scripts\python.exe -m pip install -r requirements.txt
    .\.venv\Scripts\python.exe desktop.py

For a fixed local URL when running the server directly, use
the default address at http://127.0.0.1:18865/. Pass
`--root` for the dataset and `--port` to override the default.

For the portable build:

    .\.venv\Scripts\python.exe -m pip install -r requirements-build.txt
    .\.venv\Scripts\python.exe -m PyInstaller --noconfirm Sentinel1OilSpillReviewer.spec

The build places the EXE and **_internal** under **dist/Sentinel1OilSpillReviewer**. Archive the entire directory to distribute the portable app. Third-party license texts are included under **_internal/licenses**. See [Third-party notices](THIRD_PARTY_NOTICES.md).

The optional atlas script uses Matplotlib, GeoPandas and Pyogrio. Install **requirements-atlas.txt**, make Arial available, and point the script to your dataset:

    .\.venv\Scripts\python.exe -m pip install -r requirements-atlas.txt
    .\.venv\Scripts\python.exe make_atlas.py --root "D:\Data\Persian_Gulf" --output ".\Atlas"

## Publish on GitHub

1. Extract the source ZIP and upload the contents of its source directory to the repository root. This puts **README.md** and the source files on the default branch.
2. Create a [GitHub Release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release), choose a tag such as **v1.0.0**, paste [the release notes](RELEASE_NOTES.md), and attach **Sentinel1OilSpillReviewer_Windows_x64.zip** under **Assets**.
3. Share the release page so users can download the portable ZIP from **Assets**.

This distribution contains application files only. Input imagery, Shapefiles, review history, and backups stay with the data workspace.

## Sentinel-1 Oil Spill Reviewer for Windows x64

- Paint polygons freehand or trim them with an eraser. Both tools use an adjustable radius in source-image pixels and support per-stroke undo.
- The portable launcher chooses an available local port.
- Review paired Sentinel-1 VV GeoTIFF and polygon Shapefile data in a local browser.
- Adjust lower and upper percentiles for full-scene or viewport stretch, and control outline thickness.
- Select candidates under a user-specified area threshold or drag a box to make a batch selection. Add polygons, edit vertices, and undo deletions before saving.
- Save in place with backups, resume a persistent review queue, and rescan when new files arrive.
- See a daily greeting, cumulative review and sample counts, and a 26-week review activity heatmap.

Extract the Windows x64 ZIP and run **Sentinel1OilSpillReviewer.exe**. Keep **_internal** beside the executable.
