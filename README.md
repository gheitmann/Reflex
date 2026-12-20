# Reflex for MediaPortal 1.39

Unofficial port of the **Reflex** skin (0.0.0.161 by pilehave) to MediaPortal
1.39, x86 and x64. Reflex is a native 1920x1080 skin with custom Reflex fonts,
fanart home overlays, weather, logos and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `Reflex-0.0.0.999-MP139.mpe1`, 32,404,610 bytes, 1,242 files |
| Extension GUID | `1f479ec0-f8fc-4598-ab38-77e862fa627a` |
| SHA-256 | `ac05686b3d43d35683ad03c03b57cea3276a0e1479ef823dce2662d3e585a298` |
| Static audit | 272 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts; 153 unresolved texture names are plugin/logo assets |
| Client test | x64 and x86: `Main: Skin is Reflex using theme Skin default` with real Reflex skin loaded (`Skin Folder ...\data\skin\Reflex`); Basic Home renders weather (6 C overcast), clock/date, left sidebar and clean static menu (My TV selected, Videos, Plugins, Music, Radio, Pictures, Settings); no raw #subitem labels |

## Port changes

- Skin `references.xml` version raised from 1.2.0.0 to 1.4.0.0 so MediaPortal
  1.39 accepts Reflex instead of falling back to Titan.
- Removed leading whitespace/BOM before the XML declaration in
  `musicVisualisation.xml` (parse fix).
- Added include stubs/copies for 4TR, MyTorrents, TVSeries, common.window1 and
  common.window.settings.
- Updated 1.39 window IDs: global search music 510 -> 30886, RadioTime
  now-playing 510 -> 25652, TV notify 100 -> 2019, settings general 705 -> 1016,
  topbar home 3004 -> 3005.
- Added aliases in `fonts.xml` for plugin-skin fonts (font8-22, Titan/Segoe/
  mediastream, dingbats) using Reflex fonts; installed Reflex font files to
  `%Fonts%`.
- The old Reflex BasicHome plugin does not load on 1.39; Basic Home now contains
  a static MediaPortal menu (My TV, Videos, Plugins, Music, Radio, Pictures,
  Settings) using the Reflex look, and plugin-only submenu labels are hidden.
- Outdated bundled 2011 process plugins (Reflex BasicHome plugin, FanartHandler,
  InfoService, SkinTranslations, LatestMediaHandler) are omitted; 1.39 ports or
  existing installations are used.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`Reflex-0.0.0.999-MP139.mpe1`, then select **Reflex** in the skin settings.

Origin and licence: see `NOTICE.md`.
