# Label Reviewer

**Review & Analytics Beta · Windows x64 · 15 December 2026 · API 8**

Find possible oil slicks in Sentinel-1, Sentinel-2 and Landsat 8/9 imagery, correct their outlines and inspect the results over time. The reviewer runs on your computer and opens in a browser. You can start with a single GeoTIFF or search Google Earth Engine (GEE) and process a queue of crops.

**Start with local imagery** if you want to draw or check polygons. The Windows package supports manual review without a Google account, Python installation or model weights. The interface is in Chinese. This guide uses the exact button labels alongside English instructions.

[Quick start](#quick-start) · [Earth Engine](#earth-engine) · [Local models](#local-models) · [Editing and rework](#editing-and-rework) · [Maps and charts](#maps-and-charts) · [Troubleshooting](#troubleshooting) · [Build from source](#run-from-source) · [Release notes](RELEASE_NOTES.md)

## Quick start

1. Download the **Windows x64** ZIP from the GitHub release. Extract the entire folder. Keep `Sentinel1OilSpillReviewer.exe` and `_internal` together.
2. Open the EXE, choose a writable workspace containing your imagery and click **启动审核**. Keep the launcher open while you work.
3. In the browser, select **本地审核** (Local review). Choose a pending image from the left panel. The editor overlays any matching Shapefile.
4. Press **F**, drag around a slick and release to close the outline. Use **Ctrl+Z** to undo. If the image has no layer yet, **创建 SHP 并完成** creates one beside the GeoTIFF.
5. Save the review to advance to the next image. Use **返工** (Rework) to revisit an approved image, or **成果地图** (Results map) to inspect approved layers together.

> **Keep an independent backup of your research archive.** Saving edits replaces the matched Shapefile in place. The reviewer also saves the previous layer in its workspace backup folder. The GeoTIFF stays at its original path.

### Prepare a workspace

Choose the same top-level folder each time. If it already contains `GEE_Imports` and review history, select their parent. Opening a subfolder separately gives it a different review history.

```text
OilReview/
├── Local/
│   ├── S1A_20260312T021500_roi_01.tif
│   ├── S1A_20260312T021500_roi_01.shp
│   ├── S1A_20260312T021500_roi_01.shx
│   ├── S1A_20260312T021500_roi_01.dbf
│   ├── S1A_20260312T021500_roi_01.prj
│   └── S2B_20260405T071000_roi_02.tif
├── GEE_Imports/       Earth Engine crops and their results
├── .review-data/      Review history, settings, backups and caches
└── .review-trash/     Removed pending files and restore manifests
```

- Use georeferenced `.tif` or `.tiff` files with a defined coordinate reference system (CRS). A raster alone is enough to begin drawing.
- The app matches files by **base filename across the workspace**, ignoring case. Keep each base name unique, even across subfolders. For an existing 2D polygon layer, keep `.shp`, `.shx`, `.dbf` and `.prj` together. Preserve `.cpg` when present.
- Use a sensor prefix such as `S1A`, `S2B`, `LC08` or `LC09`. Include an acquisition timestamp such as `_20260312T021500_` in UTC. The example above means 12 March 2026 at 02:15 UTC. Dates drive the charts, frequency layer and local SAR wind lookup.
- Click **刷新目录** after adding files or editing them outside the app. Changed pairs return to the pending queue. The reviewer lists ambiguous names and incomplete layers for correction.

Older workspaces may keep their state in `S1_Review/.review-data/`. The app reuses that location automatically. Back up the state folder together with the imagery and preserve relative paths.

## Earth Engine

### Connect and find imagery

1. Open **GEE 影像** and expand **Google 项目与本机推理设置**. Enter the ID or number of a Google Cloud project registered for Earth Engine.
2. Select **Google 只读授权**, complete Google's authorization in the browser, then choose **保存并验证连接**. Use your own account and project. See the [Earth Engine setup guide](https://developers.google.com/earth-engine/guides/python_install) for account and project setup.
3. Select a sensor, inclusive UTC dates and WGS84 bounds. Enter west, south, east and north coordinates or use **用地图范围**. Click **检索影像**.
4. For SAR, filter ascending or descending passes. Open a row to preview the strip assembled from slices of the same spacecraft and absolute orbit. Optical results are individual scenes with a scene-wide cloud filter.

| Sensor | Earth Engine collection | Saved crop bands in order |
| --- | --- | --- |
| Sentinel-1 IW | `COPERNICUS/S1_GRD`, 10 m VV products | VV in dB |
| Sentinel-2 MSI | `COPERNICUS/S2_SR_HARMONIZED` | B2, B3, B4, B8A, B11, B12 |
| Landsat 8 and 9 OLI | `LANDSAT/LC08/C02/T1_L2` and `LANDSAT/LC09/C02/T1_L2` | SR_B2, SR_B3, SR_B4, SR_B5, SR_B6, SR_B7 |

**光学 RGB 与拉伸** lets you choose display bands and a fixed or percentile stretch. You can calculate percentiles in the current viewport and independently clip the preview to that view. Optical exports always retain the six bands above as Float32 surface reflectance with NoData `-9999`. A finer output grid resamples coarser bands without adding detail.

### Manual crops and the download queue

Configure [local models](#local-models) before starting jobs that require inference.

| What you want to do | Control |
| --- | --- |
| Draw one or more areas on the selected image | **添加裁剪框** or **添加当前视窗** |
| Save those areas to the queue and continue browsing other dates | **加入下载队列** holds the job without downloading |
| Start all held manual jobs | **开始全部任务并执行推理** |
| Submit the current selection immediately | **立即下载并运行模型** |
| Download queued optical crops with empty editable layers | Clear **队列光学影像运行 UNet++** before starting the queue |
| Check progress, switch jobs, inspect logs or cancel a job | **任务窗格**. The × button only collapses the panel |

A manual submission accepts up to 24 rectangles, each limited to 32 million pixels. Manual crops use an EPSG:4326 grid with nominal spacing in metres. Downloads can continue while the previous crop runs through the local inference worker.

Completed crops appear in **本地待审影像** as they become available. The app writes them to `GEE_Imports` **before review**. Each import includes `provenance.json` with source and processing details. Matching imports reuse existing results. Save your edits and finish queued work before closing the service. Unfinished jobs are held in memory.

### Sentinel-1 single-scene screening

Use this route when you want the model to suggest areas for closer inspection.

1. Open an orbit preview, select **单景筛查** and choose individual source scenes using the numbered map markers or the list. Only checked scenes enter screening.
2. Click **开始单景筛查**. The 80 m pass uses SegFormer B0 when configured, otherwise B5 SCSE. The fast path requests VV power from `COPERNICUS/S1_GRD_FLOAT` and converts it to dB. The task log reports fallback processing.
3. In **候选审核**, inspect the outlines and proposed boxes. Drag corners to resize, merge selected boxes or draw missed areas. Enable **小目标** to inspect low-priority candidates that start unchecked.
4. Select **确认并精分割 · 20 m** to download and segment the checked areas. Review the resulting layers locally.

Screening can miss small or faint slicks. Use **整轨目视记录** to record whether you inspected the full strip, inspected only part of it or found conditions unsuitable. **导出记录** exports these observations. Approving a crop does not certify full-strip coverage.

### Wind and coastline checks

- **ERA5 风场** overlays regional 10 m winds from `ECMWF/ERA5/HOURLY`. Arrows point **downwind**. The numeric bearing gives the direction the wind **comes from**, clockwise from north. Amber marks speeds below 3 m/s. The app interpolates hourly components on a 0.25° grid. The 10 m value refers to height above the surface. Wind helps interpretation and leaves model inputs unchanged.
- **SAR 生成 SHP 前过滤陆地** uses ESA WorldCover 2021 to mask new SAR predictions before vectorization. Check nearshore features against the image. Coastlines may have changed. An uncached local mask needs Earth Engine access and sends grid information. Disable this filter for offline local inference when a mask is unavailable.

## Local models

The desktop app handles the interface, Earth Engine access and geospatial files. A separate Python process runs PyTorch on the local CPU or GPU. Model weights are distributed separately. Use trusted checkpoints that match the architectures below.

### Set up the inference environment

The following PowerShell example uses 64-bit Python 3.12 and the CUDA 12.6 PyTorch build. Run it from the extracted **source** directory, which contains `requirements-inference.txt`. For CPU use or a different CUDA build, substitute the appropriate [PyTorch installation command](https://pytorch.org/get-started/locally/).

```powershell
py -3.12 -m venv .venv-inference
$infer = ".\.venv-inference\Scripts\python.exe"
& $infer -m pip install torch==2.9.1 --index-url https://download.pytorch.org/whl/cu126
& $infer -m pip install -r requirements-inference.txt

# Only required for SegFormer B0
& $infer -m pip install transformers==5.26.0

# Check the selected environment
& $infer -c "import torch, rasterio, numpy; print(torch.__version__, torch.cuda.is_available())"
(Resolve-Path $infer).Path
```

Paste the final absolute path into **模型环境 python.exe** under **Google 项目与本机推理设置**. Fill in the checkpoint fields for the models you use. Choose **自动 · 优先 GPU**, **NVIDIA CUDA** or **CPU**. Auto mode falls back to CPU. The explicit CUDA option requires a working GPU environment.

| Model | Checkpoint and input | Inference window and normalization |
| --- | --- | --- |
| SegFormer B0 | [Public `best_dice.pth`](https://github.com/KrishnanDhalavai/SAR-Oil-Spill-Detection-Segmentation-SegFormer-B0/blob/f342e0415857f6e745ea2eaadba1ffcebe9b8c1f/checkpoints/best_dice.pth), one VV channel | 256 × 256, valid-pixel P2–P98 stretch |
| SegFormer B5 SCSE | User-supplied TorchScript `.pt`, one VV channel | 512 × 512, −30 to −10 dB by default, optional −50 to −10 dB |
| Sentinel-2 UNet++ | User-supplied TorchScript `.pt`, six MSI channels | 512 × 512, `(reflectance − 0.02) / 0.980001` |
| Landsat UNet++ | User-supplied TorchScript `.pt`, six OLI channels | 512 × 512, reflectance clipped to [0, 1] |

Reference B0 checkpoint SHA-256 — `0f1a64c528a51e93f1dca5481471f537e22c281845a80424c0ad9961a205ddd9`.

For SAR, provide VV in dB and label the band `VV`. An unlabelled single-band raster is also accepted. Optical models expect two output logits per pixel with oil at index 1. The loader uses band descriptions when available and assumes the [export order](#earth-engine) for six unlabelled bands. Verify third-party band order, scale and offset. Old RGB-only crops remain editable but need a new six-band export for inference.

### Compare or replace predictions

- **B5 + B0 对照** runs both SAR models on the same GEE crop and stores separate outputs. Retain one reviewed interpretation per observation for area analysis.
- **本地推理** reprocesses the current pending image in place. The app keeps the original raster, backs up an existing layer, then replaces it or creates a matching SHP. A successful run with zero detections produces an editable empty layer.
- **批量重新识别待审影像** covers **all pending Sentinel-1 VV images**, including those without SHPs. The search field only filters the visible list. Approved images and optical files are excluded. Run optical inference one scene at a time.
- New predictions remain pending. Failed scenes keep their previous layers. Cancelling a job preserves completed outputs. Check **任务窗格** for progress and logs.

**模型参数 · SAR 与光学** controls the oil probability threshold and minimum retained pixel count. For large rasters, leave enough temporary disk space for a mask of roughly one byte per input pixel. A minimum size in pixels corresponds to a different ground area at each resolution.

## Editing and rework

Open **本地审核**. Use the mouse wheel to zoom and drag in selection mode to pan. Adjust the outline width, toggle the overlay or apply a percentile stretch to the whole image or current view. Multiband imagery supports **单波段** and **RGB 合成**. These controls affect the display only.

| Key | Action |
| --- | --- |
| **V** | Select a feature. Use **编辑顶点** to adjust individual vertices. |
| **A** | Click to add vertices. Press **Enter** with the canvas focused to close the polygon. |
| **F** | Trace a freehand polygon by holding the left mouse button. Release to close. |
| **P** / **E** | Paint or erase. The size is a radius for round tips and a half-side length for square tips, in source pixels. |
| **B** | Drag a box to select intersecting polygons. Hold **Shift** to add to the selection. |
| **Delete** | Remove the selected features from the draft. |
| **Ctrl+Z** / **Esc** | Undo an edit or cancel an active drawing operation. |

**按面积选择** selects features smaller than a threshold in km² across the entire image. Inspect the selection before deleting. For a raster with no SHP and no visible slicks, choose **确认无候选面** to record an empty review.

### Correct an approved layer

1. Select **返工**. Search by acquisition date, satellite, orbit, ROI or filename. Recent saves appear first.
2. Open the image and edit it. The previous approval remains valid while you work. Previously approved empty images can receive their first SHP.
3. Choose **保存返工** to confirm the replacement or **退出返工** to leave without saving. Both return you to the pending queue.

The archive uses the review index. Normal saves advance the queue without rescanning the workspace. A saved correction counts as one activity event. The image still appears only once in the approved inventory.

## Maps and charts

| View | What it measures | How to update |
| --- | --- | --- |
| **成果地图** · Results map | Approved polygons and representative points by default. **工作目录全部 SHP** also includes pending and external layers. | **更新成果** |
| **溢油频次** · Occurrence | Distinct UTC acquisition dates on which a polygon touches a 1 km × 1 km equal-area cell in EPSG:6933. Choose Spectral, Viridis or Plasma. | Update the map and enable the frequency layer. |
| **数据图表** · Charts | Individual feature areas in logarithmic groups and the sum of areas by acquisition month. Choose a year and either **仅 GEE_Imports** or **全部已审**. | Open for the first snapshot, then click **刷新统计**. |
| **活动记录** · Activity | Reviews, checked candidates and additions by local workday. Colours rank distinct positive daily counts over 26 weeks, from purple to red. Grey means zero. | Reopen the panel. Hover for exact counts. |

**Example.** Two overlapping crops acquired on the same UTC day each contain a 2 km² polygon in the same grid cell. That cell gains **one occurrence day**. The monthly chart adds **4 km²** because it sums both records. This total can include repeated observations, overlapping crops and alternative model outputs. Frequency also depends on observation coverage. Neither chart alone establishes a change in pollution risk.

The charts calculate WGS84 ellipsoidal area in km². A multipart record is one feature. Months with reviewed imagery and zero detections show zero. Months without reviewed imagery appear as gaps. Undated layers remain visible as vectors. Use the largest-feature link to investigate an outlier in **返工**. Refreshing reuses cached areas for unchanged files.

After two hours of interaction, the header shows **已经连续工作2小时了，注意休息**. Fifteen minutes without input resets the timer. The browser stores timing information locally for each workspace.

## Recovery and data management

| Location | Contents |
| --- | --- |
| `GEE_Imports/<id>/provenance.json` | Source assets, crop grid and processing options for an imported result |
| `.review-data/progress.sqlite3` | Approval history and activity records |
| `.review-data/screening.sqlite3` | Screening results, candidate drafts and visual review records |
| `.review-data/areas-v1.sqlite3` | Reusable per-image area summaries |
| `.review-data/gee-settings.json` | Local project, device and model paths |
| `.review-data/backups/` | Previous layer components and their original paths |
| `.review-trash/` | Pending images removed with **移除本景影像**, with related files |

**Restore a removed image.** Find the removal's `manifest.json`. Move the corresponding item from its `files` directory back to the recorded workspace-relative location, then click **刷新目录**. Check for existing files at the destination first.

**Restore a previous layer.** Close the app and preserve a copy of the current layer. Locate the matching backup's `source.json`. Restore all recorded components together. For a prediction backup, use `prediction.original` for previous paths and move aside any newly created files listed under `prediction.added`. Reopen the workspace and verify the layer before approving it again.

Keep credentials, project settings, model weights, imagery, review databases and backup folders out of public repositories. Earth Engine operations and online basemap tiles require network access. Local polygon editing and chart calculations work with files on your computer.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The browser cannot connect or shows an older interface | Keep the launcher running. Save edits and finish jobs before closing an older service. Start the new EXE and use the URL it opens. By default the launcher chooses an available port. |
| The pending list is empty | Check **返工** for approved images. Verify the workspace root, refresh the directory and inspect pairing warnings. |
| Earth Engine authorization succeeds but search fails | Confirm the selected Google account has access to the project, verify the connection and check the dates and bounds. |
| A model fails to load | Check the full `python.exe` path, installed packages, checkpoint format, sensor and band descriptions. Inspect the task log. |
| Local SAR inference needs a network connection | An uncached land mask can trigger an Earth Engine request. Disable the mask for offline use. |
| Recently saved polygons are missing from a chart | Check the acquisition timestamp, year and folder scope, then click **刷新统计**. Use **更新成果** for the map. |

## Run from source

Use 64-bit Python 3.12 on Windows. Run these PowerShell commands from the source folder.

```powershell
py -3.12 -m venv .venv
$app = ".\.venv\Scripts\python.exe"
& $app -m pip install -r requirements.txt
& $app -m unittest discover -v
& $app desktop.py
```

To start directly in a workspace, choose an available port. Replace the example path with your own. Omit `--port` for automatic selection or add `--no-browser` to run without opening a tab.

```powershell
& $app desktop.py --root "D:\OilReview" --port 18865
```

### Build the Windows package

```powershell
& $app -m pip install -r requirements-build.txt
& $app -m PyInstaller --noconfirm Sentinel1OilSpillReviewer.spec
```

Distribute the entire `dist/Sentinel1OilSpillReviewer/` folder. The executable uses the historical Sentinel-1 filename and supports all three sensor families.

### Optional Sentinel-1 atlas

The source includes a separate utility for a folder of paired Sentinel-1 VV rasters and polygon layers. It writes a PDF, PNG pages and a CSV panel index. Use a dedicated input folder containing the pairs you want to publish.

```powershell
& $app -m pip install -r requirements-atlas.txt
& $app make_atlas.py --root "D:\SAR_Pairs" --output "D:\OilAtlas"
```

## Research use and acknowledgements

Dark SAR features can also arise from low winds, rain and natural surface films. Treat predictions as candidates and document your review criteria, sensor coverage and area thresholds. This Beta assists interpretation. Its software tests do not measure detection accuracy.

See the [release history](RELEASE_NOTES.md) for version-specific changes and [third-party notices](THIRD_PARTY_NOTICES.md) for bundled components. The optional basemap uses [OpenStreetMap contributors’ data](https://www.openstreetmap.org/copyright). The public SegFormer B0 checkpoint is credited in the [model table](#local-models).

Developed and documented with assistance from OpenAI ChatGPT.
