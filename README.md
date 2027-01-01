# Spur

A small Android app that records a day of skiing in eight Swiss resorts: Adelboden Lenk, Andermatt Sedrun Disentis, Arosa Lenzerheide, Davos Klosters, Engadin St. Moritz, Flims Laax Falera, Verbier 4 Vallées and Zermatt Cervinia. It notices by itself where you are. *Spur* is German for the trace a ski leaves in fresh snow.

This place only holds the app file and the maps of the resorts, so that every phone with Spur finds them. The code is not public.

## Put it on your phone

1. On your phone, tap [**spur.apk**](https://github.com/benibenj/spur-app/releases/latest/download/spur.apk). It is always the newest version.
2. Open the download. The first time, Android asks whether your browser may install apps. Allow it and go back.
3. Tap Install, or Update when you have an older Spur. Your days stay where they are.

It needs Android 8 or newer. On a Samsung, Auto Blocker may stop it: switch it off under Settings, Security and privacy. You can switch it on again afterwards.

From then on Spur finds new versions by itself and offers to install them.

## Your data

Spur uses GPS only between Start and Finish. Your days stay on your phone, and in its Google backup if you have one. From the internet it only fetches which lifts and pistes are open, what the weather was, new versions of itself, and the map of the resort where you ski. It never sends your position or your days. For everything but the map it asks for the same on every phone. The maps are here on GitHub, so GitHub sees which one your phone loads.

## Good to know

Spur is a private hobby project and no app of the resorts. Whether a lift runs or a piste is open is up to them: the signs on the mountain are right, the app may be wrong.

## Thanks to

- [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors for pistes, lifts, restaurants and buildings (ODbL)
- [swisstopo](https://www.swisstopo.admin.ch) for the heights (swissALTI3D, swissALTIRegio, DHM25), and the [BEV](https://data.bev.gv.at) for a corner that lies in Austria (CC BY 4.0)
- [Arosa Lenzerheide](https://arosalenzerheide.swiss) and [LiftRadar](https://liftradar.eu) (CC BY 4.0) for open lifts and pistes
- [MeteoSwiss](https://www.meteoswiss.admin.ch), [SLF](https://www.slf.ch) and [Open-Meteo](https://open-meteo.com) (CC BY 4.0) for the weather
- [Barlow](https://github.com/jpt/barlow), the typeface (SIL Open Font License)
- AndroidX, Jetpack Compose and Kotlin (Apache License 2.0)
