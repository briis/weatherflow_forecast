# Changelog

All notable changes to this project are documented here. Format loosely
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);

## [1.2.0] - Unreleased

### Changes

- Added year-to-date statistics sensors, calculated from WeatherFlow's daily station statistics (the data behind the Tempest app's "Year in Review"): number of observations, highest and lowest temperature, biggest daily temperature swing, total precipitation, days with rain, wettest day, solar energy (kWh/m²) and the longest freeze-free period. Dates are available as attributes. The statistics are fetched once an hour, and a failure there is only logged, so the other sensors keep working. The sensors are created when sensors are enabled.
- Bumped `pyweatherflow-forecast` to 1.3.0.

## [1.1.3] - 2026-12-14

### Changes

- Fixed the Forecast (weather) device being created with a malformed one-element device identifier `(weatherflow_forecast,)` instead of a `(domain, id)` pair. This made other integrations that read the device registry fail, e.g. Spook 6.0.0 would not start. The device now uses `(weatherflow_forecast, "<station_id>_forecast")`, and existing devices are migrated in place on startup, so device ID, area, entities and history are kept. Station ID reconfiguration now also migrates this identifier. Fixes #402.
- Note: users with several WeatherFlow entries on older Home Assistant versions may have had one shared Forecast device. It is migrated to the first entry; the other entries get a new Forecast device, and the old device may linger as an empty leftover. It is safe to delete it manually under Settings > Devices & services.

## [1.1.2] - 2026-11-05

### Changes

- Replaced the deprecated `device_registry.async_get_device` calls in the old-device cleanup with a lookup scoped to the config entry, which logged a deprecation warning on Home Assistant startup (it stops working in 2027.8). Fixes #391.

## [1.1.1] - 2026-11-05

### Changes

- Optimised the config flow's Station ID/API Token validation: reuse Home Assistant's shared HTTP session instead of creating a new one on every submission, construct the API client directly instead of dispatching it to the executor thread pool, and check for a duplicate Station ID before making any network calls so a mistaken entry fails fast.
- Optimised the data update coordinator: Station metadata (firmware revision, serial number, name) is now fetched once per coordinator lifetime instead of being re-requested from the WeatherFlow API on every poll, and the remaining sensor/station requests are made concurrently instead of sequentially.
- Removed the deprecated `CONN_CLASS_CLOUD_POLL` constant from the config flow, which logged a deprecation warning on Home Assistant 2026.11 (it is removed in 2027.5). The connection type is already declared through `iot_class` in the manifest.
- The config flow now uses `probatio`, the validation library Home Assistant switched to in 2026.10, and falls back to `voluptuous` on earlier Home Assistant versions.
- Entering a non-numeric Station ID during setup or reconfiguration now shows the "wrong Station ID" error instead of failing the flow.
- Fixed type-checking errors in the config flow and sensor platform.

## [1.1.0] - 2026-09-16

### Changes

- Added a Reconfigure option to the integration entry, so a Station ID (and API Token) can be updated in place — e.g. after a failed station is replaced with a new one — without losing existing entities, history or customizations. Home Assistant's entity and device registries are migrated to the new Station ID automatically as part of this.
- Fixed duplicate-Station-ID protection during initial setup, which was silently not being enforced.
- Several Dependicy upgrades

## [1.0.20] - 2026-07-14

### Changes

- Reverting previous change of State Class for the Precipitation Today sensor. The correct State Class for this type of sensor is TOTAL_INCREASING. Here is why:
  <br/>
  For long-term statistics correctness, the exact reset instant doesn't actually need to be midnight — what matters is the state_class. Right now precip_accum_local_day uses SensorStateClass.MEASUREMENT, which is the wrong class for a value that accumulates and periodically drops back to zero. SensorStateClass.TOTAL_INCREASING is designed exactly for this (like daily energy counters): HA's recorder detects any drop in value as a reset and excludes that delta from the sum, so it doesn't matter if the actual reset is picked up a few minutes after midnight — the LTS "sum" statistic still comes out correct.<br/>
  This closes [Precipitation today sensor resets after 12pm](https://github.com/briis/weatherflow_forecast/issues/348)

## Release 1.0.19

Date: `2026-07-02`

### What Changed

- Fixing "Intermittent Update failed: 'time' (KeyError) from the hourly forecast parser
 ". Closing [pyweatherflow_forecast #34](https://github.com/briis/pyweatherflow_forecast/issues/34) Thank you @EmmyAllEars

## Release 1.0.18

Date: `2026-06-27`

### What Changed

> [!IMPORTANT]
> I am amazed by this community. A member just donated me a brand new Tempest station, and I can now continue supporting this Integration. THANK YOU VERY MUCH!

* Migrate legacy integer unique_id to string on setup. Closes #345. Thank you @EmmyAllEars
* Various minor Dev Environment changes.

## Release 1.0.17

Date: `2026-06-12`

### What Changed

> [!NOTE]
> As my Tempest Device broke during my recent House Move, I have not had the chance to test this for real. Currently I don't have plans to aquire a new device so this will heavily limit my ability to support this going forward.


* Fixing issue [#338](https://github.com/briis/weatherflow_forecast/issues/338)

## Release 1.0.16

Date: `2026-06-11`

### What Changed

> [!NOTE]
> As my Tempest Device broke during my recent House Move, I have not had the chance to test this for real. Currently I don't have plans to aquire a new device so this will heavily limit my ability to support this going forward.


* Merging [#337](https://github.com/briis/weatherflow_forecast/pull/337) to correct the State Class to MEASUREMENT_ANGLE as this is needs to go with the new device class WIND_DIRECTION.Thank you @itsjustdeepred

## Release 1.0.15

Date: `2026-06-11`

### What Changed

> [!NOTE]
> As my Tempest Device broke during my recent House Move, I have not had the chance to test this for real. Currently I don't have plans to aquire a new device so this will heavily limit my ability to support this going forward.


* Merging [#336](https://github.com/briis/weatherflow_forecast/pull/336) to add device class WIND_DIRECTION to the Wind Direction sensor. Thank you @Twenty5Schmeckels
* Some changes to the Development Environment to keep it up to date with latest versions

## Release 1.0.14

Date: `2026-04-30`

### What Changed

> [!NOTE]
> As my Tempest Device broke during my recent House Move, I have not had the chance to test this for real. Currently I don't have plans to aquire a new device so this will heavily limit my ability to support this going forward.


* Fixing issue [#303](https://github.com/briis/weatherflow_forecast/issues/303)
* Fixing issue [#238](https://github.com/briis/weatherflow_forecast/issues/238)
* Fixing issue [#219](https://github.com/briis/weatherflow_forecast/issues/219)
  * Above all related to Config Data not being updated if changes are made after initial setup.
* Refactor the code to clean out wrong type definitions and make compatible with HA >= 2026.4

## Release 1.0.13

Date: `2025-01-14`

### Changes

* Fixing "Failed setup, will retry" with "Updated failed: 'time'". Closing [WeatherFlow Forecast #99](https://github.com/briis/weatherflow_forecast/issues/99)
* Fixing Blocking Errors in Home Assistant 2025.1
* Bumped `pyweatherflow_forecast` to V1.1.2

## [Dependabot](https://github.com/apps/dependabot) updates

## Release 1.0.12

Date: `2025-01-08`

### Changes

* Added `precipiation_icon` and `precipiation_type to Daily and Hourly Forecast.` Closing [#211](https://github.com/briis/weatherflow_forecast/issues/211)
* Fixing `invalid unique_id of type int when a string is expected`. Closing [#210](https://github.com/briis/weatherflow_forecast/issues/210)
* Bumped `pyweatherflow_forecast` to V1.1.1

## [Dependabot](https://github.com/apps/dependabot) updates

## Release 1.0.11

Date: `2024-10-21`

### Changes

* Updated French translation. Thank you @MichelJourdain
* Updated Swedish translation. Thank you @zuper83

## Release 1.0.10

Date: `2024-09-18`

### Changes

* Added `precipitation_description` sensor, which describes what type of precipitation is measured. (No Rain, Rain or Heavy Rain/Hail). **NOTE** Except for danish, the text needs translation for the other languages. Please submit a pull request if you can translate the text.
* Made changes to ensure compatability with HACS 2.0

## Release 1.0.9

Date: `2024-05-04`

### Changes

- Changed rain sensor state class to TOTAL_INCREASING, to better support statiscal sensors.

## Release 1.0.8

Date: `2024-01-27`

### Changes

- Added option to adjust number of hours returned in the hourly forecast. Min is 12 hours and maximum is 96 hours. Default is 48 hours. Closing [#74](https://github.com/briis/weatherflow_forecast/issues/74)
- As a result of this, text in the config form needs more translation for certain languages.
- Bumped dependency pyweatherflow-forecast to 1.0.11

## Release 1.0.7

Date: `2024-01-22`

### Changes

- Even though the Station has not transmitted data to WeatherFlow, the device itself, often does, so we are able to post the Voltage, Battery and Power Save Mode from the device itself.
- New binary sensor `Data Available` is added to the system. If WeatherFlow reports an empty dataset, this is set to False, and you should check your hub and see if it is still online.
- Added better error handling if user types in the wrong Station ID upon configuration. The error is now trapped, and a more detailed error message supplied.
- Bump dependency module pyweatherflow-forecast to 1.0.10


## Release 1.0.6

Date: `2024-01-20`

### Changes

This release is all about error handling. Most issues I get reported are caused by the station being offline for some reason or the sensors not reporting correctly. These two are, of course, sometimes related, but often the missing update of sensor data is caused by the Tempest device being underpowered. For a person like myself who live in the Northern Hemisphere, this always happens in the winther when there is not enough daylight to charge the battery. So after sometime the device will reduce the reporting intervals and the sensors it reports, until the time when the power is so low that it stops sending any data.

- As of this release the system will write a warning to the logfile if it detects that there is no data. It will continue working, but there will be no data in the sensors until the station comes back online.
- Also at the time of setup, if you try to add the sensors, an error will be shown if there are no sensor data, and you cannot add the sensors until the issue is resolved. The forecast can always be added.
- Finally, if you discover that sensor data is not being updated or only some of them, check the `power_save_mode` sensor. Any number here greater than 0 will mean reduced updating of sensors. You can read more about the Power Save Mode [here](https://help.weatherflow.com/hc/en-us/articles/360048877194-Solar-Power-Rechargeable-Battery)
- Bump dependency pyweatherflow-forecast to 1.0.8 (Failed setup, will retry #70 and Error while setting up weatherflow_forecast platform for sensor #69)


## Release 1.0.5

Date: `2024-01-06`

### Changes

- Fixing issue [#59](https://github.com/briis/weatherflow_forecast/issues/59). As I could not find a way to provoke the error, I cannot fully guarantee that this fix will work. If not please open a new issue with detailed logfiles.

## Release 1.0.4

Date: `2024-01-04`

### Changes

- This integration is now part of the Default HACS store. So you can delete the pointer to the Github library under *Custom Repositories*
- Added `wind_gust_speed` to daily forecast, closing [#58](https://github.com/briis/weatherflow_forecast/issues/58)


## Release 1.0.3

Date: `2023-12-23`

### Changes

- If sensors have been installed, and the user selectes to remove them again, ensure they are deleted from Home Assistant.
- Added new sensor `Precip Type` exposing an integer with the type of precipitation. Possible values are: 0 = none, 1 = rain, 2 = hail and 3 = rain+hail (Experimental)

## Release 1.0.2

Date: `2023-12-16`

### Changes

- @baylanger updated the French Translation.

## Release 1.0.1

Date: `2023-12-03`

This release is now V1.0, as all the relevant entities from the previous release are now implemented. Unfortunately my PR for getting this in to Default HACS is not merged yet, but I hope that this will happen soon, and when this does the previous integration will be removed.

### Changes

- @zuper83 updated the Swedish Translation.
- Added new sensor `Precip Intensity` that express the intensity of rain in text. (Can be translated). Closing [#41](https://github.com/briis/weatherflow_forecast/issues/41)
- Fixing wrong value and unit for the `Air Density` sensor when using the Imperial Unit System. **WARNING** When digging in to this, the Unit for the Metric system was also wrong and is changed from µg/m³ to kg/m³. You can correct the unit under the _Developer Tools_ and then _STATISTICS_ if you get a warning during startup. Closing #40


## Release 1.0.0

Date: `2023-11-18`

This release is now V1.0, as all the relevant entities from the previous release are now implemented. Unfortunately my PR for getting this in to Default HACS is not merged yet, but I hope that this will happen soon, and when this does the previous integration will be removed.

### Changes

- Bump pyweatherflow-forecast to 1.0.0
- Added new sensor `Power Save Mode` that shows the Power Mode of a Tempest device. Attributes of the sensor gives a textual explanation. For more information [read here](https://help.weatherflow.com/hc/en-us/articles/360048877194-Solar-Power-Rechargeable-Battery) Closes (#27)
- Added new sensor `Beaufort Description`, detailing the current Beaufort value with a descriptive text (For translated values please update the language file in the *translations* directory) Closes (#27)
- Added new sensor `UV Description`, detailing the current UV value (For translated values please update the language file in the *translations* directory) Closes (#27)
- Added new sensor `Staton Name`, detailing data about the Tempest Station (For translated values please update the language file in the *translations* directory) Closes (#27)
- Added new Binary Sensor `Is Freezing`. On when the Celcius temperature is below 0. (Closes #26)
- Added new Binary Sensor `Is Lightning`. On when Lightning strikes are detected. (Closes #26)
- Added new Binary Sensor `Is Raining`. On when the rain rate is above 0mm. (Closes #26)

## Release 0.3.3

Date: `2023-11-18`

### Changes

- Added new sensor `Power Save Mode` that shows the Power Mode of a Tempest device. Attributes of the sensor gives a textual explanation. For more information [read here](https://help.weatherflow.com/hc/en-us/articles/360048877194-Solar-Power-Rechargeable-Battery)
- Bump pyweatherflow-forecast to 0.6.4.

## Release 0.3.2

Date: `2023-10-17`

### Changes

- Bump pyweatherflow-forecast to 0.6.3, with a fix that ensures none of the calculated sensors fail if the sensors used to do the calculations are None.
- French translation is updated. Thank you @baylanger


## Release 0.3.1

Date: `2023-10-15`

### Changes

- Bump pyweatherflow-forecast to 0.6.1, which optimizes the number of calls to the WeatherFlow Rest API, by removing 1 call per cycle
- Bump pyweatherflow-forecast to 0.6.2, to ensure that AIR and SKY devices still can work with sensors, even without Voltage and Battery information.
- Added language file for the following language codes: **cs, de, it, nl, sv**. Please note that not all translations are complete in these files, so anyone with the knowledge of the languages, please fork this repo, change the text strings, and make a Pull Request.

## Release 0.3.0

Date: `2023-10-14`

### Changes
- **BREAKING**
  **Due to all the changes made in this release, I recommend that you remove the integration and re-add it. This will ensure all sensors are named correctly, and obsolete sensors are removed.**
  - Precipitation Minutes... sensors have been renamed. Please delete them manually if you do not follow the recommendation above.
  - Wet Bulb sensors have been renamed due to spelling error. You might need to delete the obsolete sensors manually.
- Changed icon for Cloud Base
- Add the Integration to the Default HACS store. (Not merged on release of this version)
- Bump pyweatherflow-forecast to 0.6.0
- Added `Voltage` sensor. This sensor will only be available for Tempest devices. There will be no implementation for AIR and SKY as these are deprecated devices.
- Added `Battery` sensor. This sensor is derived from the Voltage sensor above and shows the % full based on voltage amount.

## Release 0.2.2

Date: `2023-10-09`

### Changes

- **BREAKING** Removed sensor `precip` as this is only used for calculating precipitation rate - must be manually deleted.
- Sensor description added to README.md
- Fix issue [#6](https://github.com/briis/weatherflow_forecast/issues/6) wrong value in Absolute Humidity
- Added Beaufort sensor
- Added Freezing Altitude sensor

## Release 0.2.1

Date: `2023-10-08`

### Changes

- Added `visibility` sensor
- Added `cloud_base` sensor
- Added `precip_rate` sensor

## Release 0.2.0

Date: `2023-10-08`

### Changes

- Added option to add all the sensors to the Integration. If upgrading select configure button, to add the sensors.
- If sensors are enabled, the Weather Entity will use sensor data as the Current Data, to get a more realtime view.
- Integration images are added to Home Assistant Brand icons - It is the same images as the `core` integration uses, as these are the official WeatherFlow images.
- Updated the documentation

