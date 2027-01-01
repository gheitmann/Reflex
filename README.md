# Reflex for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/reflex-skin
- Original author(s): pilehave
- Licence: GNU General Public License (per the original extension listing).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **Reflex** skin (0.0.0.161 by pilehave) to MediaPortal
1.39, x86 and x64. Reflex is a native 1920x1080 skin with custom Reflex fonts,
fanart home overlays, weather, logos and plugin window skins.

## Status

Latest package: `Reflex-0.0.3.3-MP139.mpe1` (48,076,696 bytes); rebuilds `LegacyBasicHomePlugin.dll` with `SetBlank("#subitem1")` on submenu exit so stale submenu labels and arrows are cleared.

| Item | Value |
|---|---|
| Package | `Reflex-0.0.3.3-MP139.mpe1`, 47,240,116 bytes, 1,815 files |
| Extension GUID | `1f479ec0-f8fc-4598-ab38-77e862fa627a` |
| SHA-256 | `6bb17cd1d27a86544adc949fe6743aee1b47dcc60349ad8de21c9c0465bb77ef` |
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

- Legacy `<type>togglebutton</type>` controls mapped to `<type>button</type>`
  (unknown control in 1.39).

- 0.0.3.3: MPEIPlugin compatibility stub controls added to the Extensions layouts where the skin's older layout lacked the bound control ids (myextensions2.xml 9/10/11, myextensions2settings.xml 3, myextensions2info.xml 9); P4 sweep after standalone install into both portable clients: MPEIPlugin window 801 opens on all 21 complete skins x64 and x86 with 0 missing controls, 0 skin errors.
- 0.0.1.8: `myprograms.xml` adapted to the 1.39 MyPrograms layout contract: the Layout and Switch View buttons are menubutton controls (controls 2 and 5), Refresh stays control 4, and the window carries the invisible sort button stub (control 3). MyPrograms no longer logs missing control ids or button type conversion errors for Reflex. P4 sweep after standalone install into both portable clients: MyPrograms window 3 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors.
- 0.0.1.7: `RadioTime.xml` gains the Fast Presets button (control 11,
  `#RadioTime.Translation.FastPresets.Label`) between Random (10) and the
  Search button (5), taken from the RadioTime plugin's own Reflex layout.
  RadioTime no longer logs missing controls. P4 sweep: x64 53/56 windows
  open (same three pre-existing sweep failures MultiShortcut, MyMenu,
  Xtreme), x86 56/56, 0 skin errors. Open conflicts now 4: MPEIPlugin,
  MyFilms, MyPrograms, ShowTimes.
- 0.0.1.6: the released package now installs the adopted compatibility stub layouts in
  `movingpictures.xml`, `TVSeries.xml` and `mvCentral.xml`; `myLyrics.xml` gained an
  invisible compatibility stub for MyLyrics control 118 (`GuIelementProgTrack`).
  MovingPictures, MP-TVSeries, mvCentral and MyLyrics no longer log missing control
  ids. P4 sweep: x64 53/56 windows open (same three pre-existing sweep failures
  MultiShortcut, MyMenu, Xtreme), x86 56/56, 0 skin errors. Open conflicts now 5:
  MPEIPlugin (`myextensions2.xml:9-11`), MyFilms (`MyFilms.xml:8,11,21,22,36-41,2001-2003`),
  MyPrograms (`myprograms.xml:3`), RadioTime (`radiotime.xml:11`), ShowTimes
  (`ShowTimesGUI.xml:51-53,55,56`).
- 0.0.1.5: plugin layouts and media that plugin packages used to install under `%Skin%\Reflex` (570 files) are now part of the skin package; `movingpictures.xml`, `TVSeries.xml` and `mvCentral.xml` received the plugins' compatibility stub controls. Standalone sweep: 56/56 plugin windows open on x64 and x86, 0 skin errors; 9 plugins still log missing control ids from Reflex's older layouts.
- 0.0.1.4: added `Media/warning-icon.png` from the 1.39 reference skins to remove the missing-texture log error.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`Reflex-0.0.3.3-MP139.mpe1`, then select **Reflex** in the skin settings.

Origin and licence: see `NOTICE.md`.

## ShowTimes layout (0.0.2.0)

The skin now owns the ShowTimes layout: `tree/skin/Reflex/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package. The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 0.0.2.0 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (0.0.2.1)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/Reflex/MyFilms.xml` now has invisible compatibility stubs for the bound ids the layout lacked (BtnGlobalUpdates 8, fanart 11, fanart2 21, loadingImage 22, dummyFacade controls 36-41, logos 2001, 2002, 2003). The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 0.0.2.1 rebuilt with the replaced layout member(s) (tree/skin/Reflex/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (0.0.2.2)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/Reflex/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/Reflex: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 0.0.2.2 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## MyFilms detail layout compatibility (0.0.2.3)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 0.0.2.3 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (0.0.2.4)

Round-2 plugin layout fixes for MediaPortal 1.39: `2.1.png`, `TS.png`, `bluray.png`, `blurayrip.png`, `cam.png`, `dvd.png`, `dvdr5.png`, `dvdrip.png`, `screener.png`, `background.png`, `hbar1.png`, `hiddenmenu_tab_up.png`, `search_input_no_focus.png`, `SubCentral.ModifySearch.xml`, `TVSeries.Facade.xml`, `common.facade.video.title.xml`, `common.facade.video.xml`, `common.facade.xml`, `TVSeries.Facade.xml`, `TVSeries.Facade.xml`, `TVSeries.Facade.xml`, `TVSeries.Facade.xml`, `movingpictures.facade.xml`, `mpNZB.xml`, `mvCentral.xml`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 0.0.2.4 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MailTip footer buttons (0.0.3.0)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 0.0.3.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (0.0.3.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 0.0.3.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.
