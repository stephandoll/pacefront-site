# PaceFront privacy policy

**Effective date:** December 28, 2026

PaceFront is a weather and route-forecast app for cyclists and hikers. It has no accounts, no ads and no analytics.
This policy explains what leaves your phone, where it goes and why, and what stays on your phone. Items marked
*(planned)* belong to features of later versions.

## In short

- No account, no ads, no analytics and no crash-reporting tools.
- Your places, routes, trips and plans stay on your phone. PaceFront has no cloud backup.
- To get forecasts and maps, PaceFront sends the locations you ask about to weather and map services. Like any web
  service, they also see your phone's IP address.
- PaceFront's own small server, the helper, receives your access code, if you enter one, and otherwise only rounded
  locations *(planned)*, never your route files or names. In compare mode *(planned)*, those include points along a
  route, rounded to about 1 km.
- Nothing is sold, and nothing is shared for advertising.

## What leaves your phone

| What | Sent to | Why | How long it's kept |
|---|---|---|---|
| The locations you ask about (your current location, saved places, points along your routes or their area) and your IP address | Weather and map services: the National Weather Service, Open-Meteo, NOAA, USGS, BLM and USFS map services, NASA GIBS, the Iowa Environmental Mesonet and OpenFreeMap; the USDA NRCS snow-survey service and Esri's ArcGIS Online, which hosts the USGS protected-areas data *(planned)* | Forecasts, observations, map layers and map tiles, also for offline downloads *(planned)* | In the services' own logs, under their policies; PaceFront doesn't control them |
| Place names you search for | Open-Meteo | Finding places | Under Open-Meteo's policy |
| Your access code, if you enter one | The PaceFront helper, which runs on Cloudflare | Fetching the list of map layers, once a day and when you enter the code | The helper keeps only the code's SHA-256, a fingerprint that the code can't be read from, until the code is revoked. It logs no codes |
| Locations rounded to about 0.1° (roughly 10 km), state or map-tile keys, and a random install token *(planned)* | The PaceFront helper | Air quality and prepared data files *(planned)* | The helper logs no coordinates |
| Codes of the national parks your route crosses *(planned)* | The helper, then the National Park Service | Park alerts and closures | Not logged with your route |
| Locations rounded to about 0.01° (roughly 1 km), points along a route included, and an elevation band, only in compare mode *(planned)* | The helper, then MET Norway, which sees the helper, not your phone | Comparing forecast models | Never logged by the helper; cached answers hold no identifiers |
| Address text you type in search *(planned)* | Your phone's geocoding service, usually Google | Finding addresses | Under that service's policy |
| A web address you enter to import a route, and your IP address *(planned)* | The site at that address, and any site it redirects to | Importing the route | Under that site's policy |
| Sign-in codes and tokens *(planned)* | The helper, which exchanges the sign-in code and refreshes tokens without keeping them, and Ride with GPS | Connecting your Ride with GPS account | Tokens stay on your phone, encrypted |
| Your Garmin personal API key and its tokens *(planned)* | Garmin, directly | Importing your activities | They stay on your phone, encrypted |
| Diagnostics, only when you share them | Whomever you send them to | Support | You see exactly what's shared before it's sent |

- If PaceFront later reaches Open-Meteo through the helper or through an Open-Meteo server of its own, all its
  Open-Meteo requests, points along routes included, carry locations rounded to about 0.01°, which neither logs, as
  for MET Norway.
- Cloudflare, which runs the helper, sees your IP address; the helper uses it only to limit request rates. Its logs
  hold error counts, timings and quota use, but no coordinates, tokens or codes.
- Each request names the app, its version and the developer's contact, as some services require. It never names you.
- PaceFront connects only over HTTPS, and only to the services of an approved list, except a web address you enter
  to import a route *(planned)*. The helper's credentials go only to the helper.

## What stays on your phone

- Your places, routes, trips, plans and settings; cached forecasts and map tiles; offline downloads *(planned)*.
- Your last known location, with its time and accuracy, so the Now screen can fall back to it, labeled with its age,
  and for widgets and notifications *(planned)*.
- Your access code, which goes only to the helper, and keys and tokens *(planned)*: encrypted with a key that Android's
  keystore holds.
- A diagnostic log of which data services PaceFront called and when, how long each call took, error codes and
  request-budget use, and the type and time of any crash or "app not responding" error, with the app's version and
  where in the code it happened. It holds no names, keys, tokens, error messages or exact locations; any location in
  it is rounded to about 10 km.
- Notifications and widgets *(planned)* are prepared on your phone; no PaceFront server keeps your places or plans.
- There is no cloud backup: Android's backup is off for PaceFront. Export your data to keep a copy *(planned)*.
  Uninstalling PaceFront deletes everything it stored.

## Location

- PaceFront asks for your location only while you use it: approximate location first, precise location if you
  choose.
- It never asks for background location. Background checks for alerts *(planned)* use your last known location, with
  its age, or your saved places.
- Without location access, PaceFront works with the places you search for or save.

## Notifications *(planned)*

On Android 13 and later, PaceFront asks for permission to notify you when you turn on a notification. To check for
alerts and changes, it sends the locations of your saved places, your last known location and your plans to the
weather services listed above, from your phone.

## Access code

PaceFront works without an access code, but then its map layers don't get updates. The person who shared PaceFront with
you can send you a code, which you enter in Settings. It opens the files on the helper, and nothing else. Each phone has
a code of its own, so that one can be revoked without the others; it holds nothing about you. You can replace or remove
it in Settings at any time.

## Connected accounts and keys *(planned)*

You can connect Ride with GPS and add a Garmin personal API key. Keys and tokens are stored encrypted on your phone.
Garmin keys and tokens go only to Garmin; Ride with GPS tokens go to Ride with GPS, and through the helper when
they're refreshed. You can disconnect an account or remove a key at any time.

## Diagnostics

When you share diagnostics from Settings, PaceFront shows you exactly what will be shared first: the diagnostic log
described above, app and Android versions, a settings summary, and each data service's state and request use. They
contain no route names, exact locations, access codes, keys or tokens. Nothing is sent automatically.

## Installing PaceFront

PaceFront is shared as an app file (APK) by its developer, not through an app store, so no store collects
install or crash statistics. When you install it, Android may check the app with Google, under Google's terms.
PaceFront adds no analytics or crash-reporting code: crashes are noted only in the diagnostic log on your phone.

## Your choices

- Turn off location access, or allow only approximate location, in Android's settings.
- Delete places, routes and plans at any time. "Clear cache" removes cached data and keeps your places, routes,
  trips, plans and downloads.
- Export your routes, trips and places to a file, and import them again *(planned)*.
- "Delete all data" removes everything, keys and caches included *(planned)*.

## Children

PaceFront isn't directed at children and asks no one for a name, email address or other contact details. Its helper
uses IP addresses only to limit request rates, and access codes and install tokens *(planned)* only to protect its files
and endpoints. The services above handle the locations they receive under their own policies.

## Changes to this policy

When PaceFront changes what it sends or keeps, this policy changes with it, and the effective date above changes.

## Contact

Ask the person who shared PaceFront with you, or open an issue at
[github.com/stephandoll/pacefront-site/issues](https://github.com/stephandoll/pacefront-site/issues). Issues are public:
don't post personal details there, such as your name, your places and routes, or your diagnostics.

GitHub hosts those issues, this page and PaceFront's downloads, under its own
[privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
