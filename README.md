# LasGuide: a desktop app that turns LiDAR into orienteering base maps, on and offline

**Latest Help Guide (PDF):** [LasGuide-Help-Guide-latest.pdf](https://github.com/WildTerrainNavigation/LasGuide-releases/blob/main/docs/LasGuide-Help-Guide-latest.pdf) · [this version, 1.8.1](https://github.com/WildTerrainNavigation/LasGuide-releases/blob/main/docs/LasGuide-Help-Guide-1.8.1.pdf) · [older guides](https://github.com/WildTerrainNavigation/LasGuide-releases/tree/main/docs/archive) · **Wiki:** [LasGuide Wiki](https://github.com/WildTerrainNavigation/LasGuide-releases/wiki)

<a href="https://github.com/WildTerrainNavigation/LasGuide-releases/wiki/Finding-LiDAR"><img src="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/lidar-coverage-small.png" alt="World map of LiDAR and MapAnt coverage in LasGuide" width="480"></a>

<img src="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/naoc-table-cta.png" alt="See Will at the North American Orienteering Championships, December 27, 2026 – January 2, 2027, southern Arizona. Stop by the LasGuide table, bring your questions and see LasGuide in person." width="540">

[LasGuide Android and web preview help (PDF)](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/download/v1.6.9/LasGuide-Android-and-Web-Help.pdf)

LasGuide is free for personal, club, school and other non-commercial use under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).

The map drawing is done by pullauta (Karttapullautin), a separate program under the [GPL-3.0](https://github.com/karttapullautin/karttapullautin).

![From a LiDAR file to an orienteering base map](docs/flow/flow.png)

[![Downloads](https://img.shields.io/github/downloads/WildTerrainNavigation/LasGuide-releases/total?label=downloads&color=1a6b3c)](https://github.com/WildTerrainNavigation/LasGuide-releases/releases)

## Download

**Current version: [v1.8.1](../../releases/tag/v1.8.1)** (released 2026-12-20).

| Your computer | Download |
|---|---|
| Windows 10/11 (64-bit), installer (recommended) | [`LasGuide-Setup-x64.exe`](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest/download/LasGuide-Setup-x64.exe) |
| Windows 10/11 (64-bit), portable (no install) | [`LasGuide-windows-x64.zip`](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest/download/LasGuide-windows-x64.zip) |
| Mac with Apple Silicon (M1, M2, M3, M4…) | [`LasGuide-macos-arm64.dmg`](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest/download/LasGuide-macos-arm64.dmg) |
| Mac with an Intel processor | [`LasGuide-macos-x86_64.dmg`](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest/download/LasGuide-macos-x86_64.dmg) |
| Linux x86_64 (Ubuntu 22.04+ / Debian 12+) | [`LasGuide-linux-x86_64`](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest/download/LasGuide-linux-x86_64) |

**LasGuide Android: [1.5.10](../../releases/tag/android-v1.5.10)** (released 2026-12-17). Free for non-commercial use.

| Your phone | Download |
|---|---|
| Android 7 or later | [`LasGuide-Android.apk`](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/download/android-v1.5.10/LasGuide-Android.apk) |
| Android preview | [Android view](https://lasguide-android-preview.pages.dev/) |
| iPhone preview | [iPhone view](https://lasguide-android-preview.pages.dev/?device=iphone) |

## How a map gets made

**Start.** Open LasGuide and choose how you want to begin.

![Start](docs/flow/01-start.png)

**1 Load LiDAR.** Add a .laz file. The map shows the ground the points cover.

![Load LiDAR](docs/flow/02-load-lidar.png)

**2 Process options.** Pick the map type and what to build, such as a hillshade.

![Process options](docs/flow/03-process-options.png)

**3 Run.** Press Start. Each step turns green with a tick when it's done.

![Run](docs/flow/04-run.png)

**4 Layers.** Compare hillshade, vegetation and the other layers.

![Layers](docs/flow/05-layers.png)

**5 Tune.** Set how thick the forest is, and where the streams begin.

![Tune](docs/flow/06-tune.png)

**6 Map preview.** The finished base map sits on the ground you mapped.

![Map preview](docs/flow/07-map-preview.png)

**7 Make map.** Check the preview, then save the .omap for OpenOrienteering Mapper.

![Make map](docs/flow/08-make-map.png)

## What it does

- **Find LiDAR:** draw your area on the map and the app lists the LiDAR that covers it: USGS in the US, NRCan in Canada and LidarBC in British Columbia. Where it can (⚡), it downloads only your area, fast. **Files › Download European LiDAR…** covers Finland and Sweden.
- **Crop:** draw a box or a polygon, even before adding files, or use a park's outline plus a buffer. Only the points inside are used, and the map is blank outside your area and your data.
- **Map type:** Forest 1:10000 or Forest 1:7500 (ISOM), and Sprint 1:3000, 1:4000 or 1:5000 (ISSprOM).
- **Lakes and ponds** are found in the LiDAR and shown in blue, with no contours on water.
- **Old LiDAR** with no ground points marked still makes a map: the app asks first, then marks the ground itself.
- **Files with no location:** type the place name once, and the app finds the coordinate system that puts the files there.
- **Map:** reprojects to UTM meters, merges tiles, makes a hillshade and runs pullauta. You can watch the result on the built-in map.
- **Big areas:** files bigger than 2.5 km on a side are split into blocks of about 2 × 2 km, mapped side by side and merged back into one map (`OUT/merged/`). A 10 × 10 km area took about 8 minutes on our 8-core test computer.
- **OpenOrienteering Mapper:** every run saves a georeferenced `.omap` on ISOM / ISSprOM symbols. **Files › Check file origin…** tells you whether an `.omap` was made by LasGuide and edited since.
- **Updates:** at start, LasGuide tells you when a newer version is out (at most once a day). On Windows, **Update now** downloads and runs the new installer (checked against SHA256SUMS.txt); if anything goes wrong it opens the download page. **Files › Check data sources…** shows which LiDAR download services your computer can reach.
- **Several projects:** one window per project (**View › New window**, Ctrl+N), listed under **View › Windows**. **Files › New project…** starts over after asking.
- **Light or dark:** **View › Theme**.

![The finder in dark mode: Download at the top](docs/finder_dark.jpg)

## First launch

- **Windows (installer):** run `LasGuide-Setup-x64.exe`. By default it installs for your user only (no admin rights needed) and adds a Start-menu entry. Uninstall it from Apps & features. If the app is open, Setup closes it first.
- **Windows (portable):** unzip `LasGuide-windows-x64.zip` and run `LasGuide.exe` from a folder you can write to.
- **macOS:** open the `.dmg` and drag `LasGuide.app` to Applications.
- **Linux:** download `LasGuide-linux-x86_64`, mark it executable (`chmod +x`), and run it.

On first Start the app downloads the matching pullauta program automatically.

## Why does my computer warn me about this app?

LasGuide is a professional project, free for non-commercial use. The installers aren't code-signed, so the first time you open LasGuide your computer may show a warning. It only means the app isn't signed, not that anything is wrong with it.

- **Mac:** the first time, right-click the app, choose **Open**, then **Open** again. On newer macOS, go to System Settings › Privacy & Security and click **Open Anyway**.
- **Windows:** if SmartScreen appears, click **More info**, then **Run anyway**.

## Support

LasGuide is free for personal, club, school and other non-commercial use. Optional support helps fund bug fixes and new features: [Buy me a $5 coffee](https://paypal.me/wildterrainnav/5USD) (PayPal). In the app, use **SUPPORT LASGUIDE** (top right) or **Help › Support LasGuide…**.

## Feedback

In the app, **Help › Report a problem…** opens the bug form with the app version, Windows and the last step and last error filled in (file names, names and coordinates are taken out, and you see the form before anything is sent). **Help › Suggest a feature** opens the idea form. Or use the [forms here](../../issues/new/choose). You need a free GitHub account.

## License

Free for personal, club, school and other non-commercial use under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). For commercial use, send a [Commercial use request](../../issues/new?template=commercial_use.yml).

pullauta (Karttapullautin) is a separate program under the GPL-3.0 ([source](https://github.com/karttapullautin/karttapullautin)).

## Help

[Help Guide](https://github.com/WildTerrainNavigation/LasGuide-releases/wiki/Getting-Started)

[lasguide.app](https://lasguide.app)

## LiDAR and MapAnt coverage maps

[Full country and region tables on the LiDAR availability wiki](https://github.com/WildTerrainNavigation/LasGuide-releases/wiki/LiDAR-availability)

**Worldwide**

<a href="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/world-lidar-lasguide.png"><img src="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/world-lidar-lasguide.png" alt="World map of LiDAR and MapAnt coverage in LasGuide" width="720"></a>

**Europe**

<a href="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/europe-lidar-lasguide.png"><img src="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/europe-lidar-lasguide.png" alt="Map of Europe: LiDAR coverage and MapAnt projects in LasGuide" width="680"></a>

**Germany**

<a href="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/germany-lidar-lasguide.png"><img src="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/germany-lidar-lasguide.png" alt="Map of Germany: LiDAR coverage by state and MapAnt states in LasGuide" width="680"></a>

**Canada**

<a href="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/canada-lidar-lasguide.png"><img src="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/canada-lidar-lasguide.png" alt="Map of Canada: LiDAR coverage by province and territory in LasGuide" width="680"></a>

**United States**

<a href="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/united-states-lidar-lasguide.png"><img src="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/united-states-lidar-lasguide.png" alt="Map of the United States: LiDAR coverage by state in LasGuide" width="680"></a>

**Italy**

<a href="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/italy-lidar-lasguide.png"><img src="https://raw.githubusercontent.com/WildTerrainNavigation/LasGuide-releases/main/docs/images/italy-lidar-lasguide.png" alt="Map of Italy: LiDAR official pages by region in LasGuide" width="680"></a>
