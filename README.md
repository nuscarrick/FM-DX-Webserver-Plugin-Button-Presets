# Preset Buttons plugin for FM-DX Webserver

Version 1.1 (RadioDataCenter): the FMSCAN preset bar only.

- One bar of 10 buttons under the tuner panel: assigned favorites from the portal (locked) and the user's own presets, stored on the portal per user and tuner (not in the browser).
- Click a button to tune; right-click (long press on touch) on an own preset or an empty box to save the current frequency, delete, or cancel.
- Needs an FMSCAN tuner: the tuner's `web/js/user-presets.js` provides `window.fmscanPresets`. Without it the plugin logs a warning and shows nothing.
- The original plugin's local banks, logos, import/export, help popup and update check were removed (they never ran on FMSCAN tuners). The history of the original plugin (by AmateurAudioDude, MIT) follows below.

On FMSCAN tuners the plugin is deployed by the tuner repository (fm-dx-webserver): `plugin_sources/FM-DX-Webserver-Plugin-Button-Presets` is this repository as a submodule, `update_plugins.sh` copies `ButtonPresets.js` and the `ButtonPresets` folder into `plugins/`.

## History of the original plugin

v1.3.5
------
* Added option to support/deny any custom fonts used
* Exporting presets filename now includes Webserver name
* Fixed default menu location positioning for mobile (portrait)
* Fixed antenna command being sent on recall only when required

v1.3.4
------
* Added option to highlight currently tuned preset
* Added keyboard shortcuts `[` and `]` to navigate visible presets
* Fixed frozen tooltip when "Show All Presets" option is available

v1.3.3
------
* Stores/recalls antenna setting if applicable
* Popup now uses native window

v1.3.2
------
* Uses WebP for default icon
* Checks if .webp or .svg extension exists for any missing .png files
* Updated Themed Popups version

v1.3.1
------
* Fix for FM-DX Webserver v1.3.7 compatibility issues

v1.3.0
------
* Added option to place bank selection buttons inside dashboard panel

v1.2.9
------
* Fix for FM-DX Webserver v1.3.5 compatibility issues

v1.2.8
------
* Fix for FM-DX Webserver v1.3.4 compatibility issues

v1.2.7
------
* Fixed iOS compatibility issue

v1.2.6
------
* Added option to adjust quantity of banks ranging from 3 to 8

v1.2.5
------
* Minor fix for FM-DX Webserver v1.3.1 compatibility

v1.2.4
------
* Minor bug fixes

v1.2.3
------
* Added toast notifications if available (FM-DX Webserver v1.2.8+)

v1.2.2
------
* Changed show all presets to optional menu for per-user setting

v1.2.1
------
* Fixed rounding error & decimal places display

v1.2.0
------
* Added import/export presets
* Added option to show all presets

v1.1.5
------
* Added themed popup

v1.1.4
------
* Minor styling fixes

v1.1.3
------
* Keyboard shortcuts added: SHIFT + S to store preset, SHIFT + R to reset preset

v1.1.2
------
* Fixed button alignment when chat is disabled
* Clean up code formatting

v1.1.1
------
* Using frosted glass effect to compliment FM-DX Webserver design
* Added option to set default frequencies
* Optional default logo when no logo is found

v1.1.0
------
* Public release.
* Adds station logo to preset button if it exists.

v1.0.1
------
* Increased 10 presets to 3 banks containing 10 presets each.

v1.0.0
------
* Initial release.
