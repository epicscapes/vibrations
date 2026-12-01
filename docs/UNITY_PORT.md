# Flow Drift → Unity: Portierungs-Spezifikation

Stand: Web-Version **v0.28.0** (Repo `epicscapes/vibrations`, Branch `main`).
Ziel: Flow Drift als native Unity-App für die **Meta Quest 3** nachbauen – gleicher Look, gleiches Verhalten, gleiche Steuerung, mindestens gleiche Performance.

Diese Datei beschreibt *was* die Experience tut und *wie* sie gebaut ist. Die **verbindliche Quelle für exakte Formeln und Shader** sind die Dateien im Repo
(siehe Abschnitt 2) – bei Abweichungen gilt der Code. Zusätzlich beschreibt `CLAUDE.md` (Abschnitt „Flow Drift“) jedes Feature mit Begründung.

---

## 1. Was Flow Drift ist

- Meditative VR-Experience: Eine **Glasmurmel** (Radius 0,3 m) rollt durch eine endlose, sehr dunkle **Hügellandschaft** (Magenta/Violett/Indigo, Aurora-Himmel, Bodennebel).
- **Antrieb durch Summen** ins Mikrofon (Lautstärke = Schub, Tonhöhe = Farbton der ganzen Szene). Alternativ Trigger, Handgeste (Om-Mudra) oder Taste.
- Gelenkt wird mit dem **Blick** (+ Stick/Handlenkung), die Ansicht dreht per linkem Stick oder **Kopfneigung**.
- Man sammelt schwebende **Goals** ein; manche erzeugen **Begleitkugeln**, die magnetisch hinterherrollen und schnurren.
- **Springen**, **Fliegen** (Arme ausbreiten → Kolibri-Flügel), **Bremsen**.
- Kamera stufenlos von **POV** (direkt über der Kugel) bis **Third Person**. Künstliche Fortbewegung ist ausdrücklich gewünscht, Drehungen fließend **ohne Vignette**.
- Gestaltungsprinzip: ruhig, langsam, dunkel, weiches Licht, nichts Hektisches. Performance-Ziel Quest 3: **150 % Supersampling bei 72 Hz** bzw. **100 % bei 120 Hz**, stabil.
- Alle UI-Bezeichnungen sind **englisch** (bleibt so). Kommentare/Doku dürfen deutsch sein.

## 2. Quelldateien (Ground Truth)

| Datei | Inhalt |
|---|---|
| `flowdrift.js` | Hauptmodul: Einstellungen (`SECTIONS`), Zustand, Physik (`update`, `updateVertical`, `updateGoals`), Begleiter, Partikel-Logik, Kamera-Rig, XR-Frame-Schleife, Eingabe (Controller, Hände, Kopfneigung), Draw-Reihenfolge (`drawWorld`) |
| `flowshaders.js` | Alle GLSL-Shader (ES 3.00): `TERRAIN_GLSL`, `BASE_GLSL` (Farben), `SKY_GLSL`, `SOFT_GLSL`, `NOISE_GLSL`, `DITHER_GLSL`, `GLIT_GLSL`, sky/terrain/ball/spark/ring/ribbon/glow/wing/shaft/mote/bloom-Shader |
| `shaders.js` | `COLOR_GLSL` (`hueShift`, YIQ-Rotation) – wird von flowshaders importiert |
| `flowsound.js` | Synthetisierter Klang: Rollen, Flügel, Chime, Aufprall, Klicken, Schnurren, generative Musik, HRTF-Panner |
| `audio.js` | `HumDetector` (Summen: RMS + Autokorrelation) und `VoiceFX` (Stimmeffekte) – geteilt mit Soothing Ripples |
| `gestures.js` | Handgesten als **reine Logik** (25 Gelenke je Hand → Aktionen). 1:1 nach C# portierbar |
| `flowtrack.js` | Spuren im Boden (Höhen-RenderTexture, Ping-Pong, Stempeln) |
| `flowpost.js` | Bloom (optional) |
| `vrmenu.js` | VR-Menü (Canvas-Textur, Akkordeon, Laser + Fingertippen) |
| `mat.js` | Matrix-/Vektor-Helfer |
| `flowprof.js` | Profiler (`?profile=1`) – nur als Referenz für die Messpunkte |

Live-Version zum Vergleichen: `https://epicscapes.github.io/vibrations/?exp=flow` (Quest-Browser). `?debug=1` legt den Zustand als `window.__fd` offen.

## 3. Empfohlener Unity-Stack

- **Unity 6 LTS**, **URP** (Forward), Zielplattform Android/Quest 3, **OpenXR** mit Meta-Features (Meta XR Core SDK bzw. Unity OpenXR Meta).
- **Single Pass Instanced** Stereo → alle eigenen Shader brauchen die Stereo-Instancing-Makros (`UNITY_VERTEX_INPUT_INSTANCE_ID`, `UNITY_VERTEX_OUTPUT_STEREO`, `UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX`, …).
- **Handgeschriebene HLSL-Shader** (kein Shader Graph): Die Shader sind stark prozedural (Raytracing in der Murmel, analytisches Gelände, Arrays von Uniforms). 1:1-Übersetzung GLSL → HLSL ist der schnellste und genaueste Weg.
- **MSAA aus**, **HDR aus**, **Post-Processing aus** (außer optionalem Bloom), **kein Tonemapping**, keine Unity-Lichter/Schatten (alle Beleuchtung ist eigen im Shader).
- **XR Hands** (com.unity.xr.hands) für Handgelenke, **Meta Aim Hand** für den System-Menü-Pinch der linken Hand.
- **XR Interaction Toolkit** nur für das Menü (Poke- und Ray-Interactor auf World-Space-Canvas) – optional; das Menü kann auch eigen gebaut werden.
- **Meta XR Audio SDK** (Spatializer) für binaurale Klänge; Unity `Microphone` für das Summen.
- Einstellungen in `PlayerPrefs` (Schlüssel wie im Web: `fdThrust` usw.).

## 4. Koordinaten & Konventionen (wichtig!)

- Web: rechtshändig, y oben, **Vorwärts = −z**. Unity: linkshändig, y oben, **Vorwärts = +z**.
- Empfehlung: Weltpositionen direkt als Unity-Koordinaten übernehmen (x, y, z gleich), `terrainH(x, z)` unverändert. Nur **Richtungen/Winkel** anpassen:
  Web-Blickrichtung aus yaw: `(-sin yaw, -cos yaw)`; in Unity entsprechend `(sin yaw, cos yaw)` mit eigener Vorzeichen-Prüfung.
  Drehsinn von yaw (Web: yaw kleiner = Ansicht nach rechts) in Unity neu festlegen und an Stick/Kopfneigung prüfen.
- Rollen der Kugel: Achse = `cross(up, Schritt)`, Winkel = Strecke / Radius. In Unity mit `Quaternion.AngleAxis` visuell prüfen (Oberseite muss in Fahrtrichtung laufen).
- Alle Zeiten in Sekunden, Längen in Metern, Farbtöne (`hue`) in Radiant.
- **Farbraum**: Die Web-Version schreibt Shader-Werte direkt in den sRGB-Bildpuffer (keine Konvertierung). In Unity (Linear Color Space) werden Ausgaben noch nach sRGB umgerechnet → alles würde heller/flauer.
  Lösung: Projekt in **Linear** lassen, aber in jedem eigenen Shader am Ende `col = SRGBToLinear(col)` (bzw. `pow(col, 2.2)`) anwenden, und alle Farbkonstanten als „sRGB-Werte“ behandeln.
  Dithering dann **vor** der Umrechnung im sRGB-Raum anwenden (es soll ±½ Stufe des 8-Bit-Ausgangs treffen). Mit Screenshots aus der Web-Version vergleichen.

## 5. Frame-Ablauf

Pro Frame (Reihenfolge wie in `xrFrame` / `previewFrame`):
1. **Eingabe lesen**: Kopf-Pose, Controller, Hände (Gelenke → `HandGestures.update`), Menü-Taste, Kopfneigung (Roll).
2. **Blickrichtung** `headFwd` = Kopf-Vorwärts, um die Rig-Drehung `yaw` gedreht, auf xz projiziert (nur übernehmen, wenn Länge > 0,2).
3. `update(dt)` (dt ≤ 0,05 s): Summen, Farbton, Ansicht drehen, Physik, Rollen, Flug/Sprung, Pfad, Ringe, Ribbon-Historie, Goals, Begleiter, Kollisionen, Partikel, Klang.
4. `updateRig(dt)`: XR-Ursprung folgt weich der Kugel.
5. `prepareFrame`: Spuren-Textur aktualisieren (**vor** dem Rendern in den XR-Puffer, sonst wirkt Foveated Rendering nicht), Partikel-Puffer hochladen, Ribbon-Mesh bauen, Goal-/Hand-Sprites.
6. Rendern je Auge: **Kugeln → Gelände → Himmel (ferne Ebene, LEQUAL)** → additive Effekte (Lichtstrahlen, Pfad/Splitter/Partikel, Umgebungspartikel, Goals/Hände, Ribbon, Ringe, Flügel) → optional Bloom → VR-Menü.
7. Audio-Hörer = Kopf in Weltkoordinaten.

## 6. Gelände (Level 1 „Rolling Hills“)

```
terrainH(x,z) = 1.1·sin(0.17x)·cos(0.14z) + 0.55·sin(0.071x + 0.113z + 1.3) + 0.30·sin(0.29(x−z) + 0.7) + 0.18·cos(0.43x + 0.21z)
```
- Identisch in C# (Physik) und HLSL (Vertex-Shader, Fragment-Normale, weiche Schnitte, Lichtstrahlen, Partikel) – **immer synchron halten**.
- Gradient numerisch (zentrale Differenz, e = 0,05); im Shader `terrainN` analytisch/numerisch wie in `TERRAIN_GLSL`.
- Mesh: Gitter **120 × 120** Zellen über **110 m**, nicht-linear verteilt: `g = (uv−0.5)·2; g = 0.45·g + 0.55·sign(g)·g²` → Mitte ≈ 0,41 m Rasterweite, Rand ≈ 1,4 m.
  Das Mesh wandert mit der Kugel und rastet auf die **mittlere Rasterweite** (0,45·110/120 m) ein (gegen Flimmern). Höhe im Vertex-Shader aus `terrainH`.
  In Unity: Mesh einmal erzeugen (UV 0..1), Position per Shader-Uniform `uOrigin`, **Bounds groß setzen** (sonst Frustum-Culling).
- Weitere Levels sind vorgesehen (`fdLevel`), brauchen eigene Höhenfunktion in C# und HLSL.

## 7. Hauptkugel: Physik

Konstanten: R = 0,3 m, g = 9,81. Zustand: `pos (xyz)`, `vel (xz)`, `vy`, `rot (3×3)`.
- **Antrieb** `propel` folgt Ziel `goal = max(hum.level, Taste/Halten ? 0.7 : 0, trigger·0.8, handAccel) · (1 − brake)` mit Rate 6/s.
- **Richtung**: `dir = headFwd`; mit Stick/Handlenkung `(sx, sy)` (Betrag > 0,15): `dir = normalize(fwd + (fwd·(−sy) + right·sx)·1.5)`.
- **Beschleunigung** (xz): `a = −slope·∇terrainH + dir·propel·fdThrust`, `slope = 5/7·g·0.6·grounded·(1 − brake)`.
- **Dämpfung**: `vel *= exp(−(fdFriction + brake·1.6 + brakeBoost·1.2)·dt)`; bei brake > 0,5 und Tempo < 0,06 m/s → Stillstand; Tempo auf `fdMaxSpeed` begrenzen.
- **Rollen**: `rot = AxisAngle(normalize(cross(up, Schritt)), |Schritt|/R) · rot`, regelmäßig orthonormalisieren.
- **Innere Schalen** (3) drehen um dieselbe Achse, Faktor `1 + (1/rk − 1)·fdLayerSpin` mit `rk = min((0.8 − 0.22k)·fdLayerScale, 0.95)` → kleinere drehen schneller.
- `moveDir` = Geschwindigkeitsrichtung (bei Tempo > 0,2), sonst `dir`.

### Vertikal (Sprung, Flug, Landung) – `updateVertical`
- `groundSmooth` folgt `terrainH` mit Rate 1,2/s. `floor = terrainH + R`, `onGround = y ≤ floor + 0.02`.
- **Flügel** `wing` folgt `wingGoal` (0..1): Anstieg 1,6/s am Boden, **5/s in der Luft** (Schnellstart aus dem Sprung), Abfall 1/s.
  In der Luft mit wingGoal > 0,3 und vy < 0: `vy *= exp(−dt·4·wingGoal)` (fängt den Fall ab).
- **Sprung** (Flanke, nur am Boden): `vy = 4.3`.
- Schwerkraft `−g·(1 − wing)`; bei wing > 0,02 Feder zur Zielhöhe
  `target = max(groundSmooth + R + wing·(1.7 + 0.2·sin(0.9t)) + 0.07·sin(2.3t)·wing, floor + 0.15·wing)`, `acc += ((target − y)·6 − vy·2.6)·wing`.
- **Landung** mit vy < −1,2: Aufprallklang (Stärke −vy/6), Treffer-Ripple nach unten (Stärke min(−vy/4, 1)), Partikelkranz (`landBurst`), Rückprall `vy = −vy·0.22` (unter 0,4 → 0).
- `grounded = max(0, 1 − (y − floor)/0.08)`; in der Luft: kein Hangabtrieb, kein Pfad, kein Rollgeräusch.

## 8. Begleitkugeln

- Entstehen beim Einsammeln eines Goals mit `companion = true` (Wahrscheinlichkeit `fdCompanion`). **Maximal 3**; kommt ein vierter, schrumpft der älteste in 1,2 s weg (Licht und Schnurren blenden mit aus).
- Zufällig je Kugel: Radius `0.12·(0.75..1.3)`, Farbton-Versatz `−0.2..0.55`, Helligkeit `0.7..1.3`, Zug `0.6..1.4`, Bremsen `0.6..1.4`, Wander-Radius `0.3..1.1`, Wander-Tempo `±0.15..0.6`,
  Schlingern (Frequenzen `0.4..1.3`, Stärke `0.3..1.2`), Vibration `buzz 14..24 rad/s`, Atmen `1.2..2.2 rad/s`.
- **Physik** (immer am Boden, unabhängig von Blick/Kamera): Zielpunkt wandert um die Hauptkugel (`wa = phase + t·wanderSpeed + 1.2·sin(0.31t + 3·phase)`);
  `gap = max(d − 0.6·(R + r), 0)`, Zug `fdMagnet·magnet·gap·(1 + 0.35·gap)`, `near = exp(−2.5·gap)·brake`,
  `vel += (Richtung·Zug − (vel − ballVel)·(0.4 + 2.6·near) − 5/7·g·0.6·∇h + Schlingern)·dt`.
- **Kollisionen** (Kreise in xz, Hauptkugel nur wenn < 0,3 m über Boden): Gewichte Hauptkugel 0,1 / Begleiter 0,9 (untereinander 0,5/0,5), Rückprall 0,25.
  Bei Annäherungstempo > 0,08: Treffer-Ripple auf beiden Kugeln (Stärke min(v/1.5, 1)); an der Hauptkugel leuchtet der Begleiter auf (`flash`: schnell an mit Rate 25/s, Ziel klingt mit exp(−1.4t) ab, Helligkeit × (1 + 2.2·flash)).
  > 0,12: Splitter-Partikel (gedrosselt 0,15 s je Paar). > 0,25: gläsernes Klicken (gedrosselt 0,12 s).
- **Schnurr-Vibration**: `purr = (0.65·sin(buzz·t) + 0.35·sin(0.63·buzz·t + phase))·(0.6 + 0.4·sin(breath·t + phase))`; Größe × (1 + 0.022·purr), Helligkeit × (1 + 0.07·purr).
- Ständig steigen ~7 Glitzerpartikel/s von ihrer Oberfläche auf (`fdMotes`).

## 9. Goals

- `fdGoals` (Standard 30) Stück, mit fester Saat verteilt im Ring 6–55 m um den Start; Ersatz nach Einsammeln 25–55 m entfernt, Auffüllen 20–55 m.
- Schweben auf Kugelmitten-Höhe `terrainH + R + 0.04·sin(1.5t + phase)`, Leucht-Sprite (Größe 0,45 m, Begleiter-Goal 0,6 m), Puls `0.8 + 0.3·sin(2.2t + phase)`.
- Einsammeln bei 3D-Abstand < R + 0,12 m → 160 Partikel (`explode`), Chime, ggf. Begleiter.

## 10. Kamera / Rig / Ansicht

- XR-Ursprung (Rig) = Translation `rigPos` · RotationY(`yaw`). Weltansicht = HMD-Ansicht im Rig.
- `fdCam` t (0 = POV, 1 = Third Person): Augenziel = Kugel + (0, 0.55 + 1.05t, 0) + „hinten“·3.2t; nie tiefer als Gelände + 0,6 m.
  `rigPos` folgt mit `k = 1 − exp(−dt·(6 + 10·(1 − t)))` (POV straffer).
- Ansicht drehen: linker Stick / A-D mit `fdTurn` °/s, flüssig, ohne Vignette.
- **Kopfneigung** (`fdTilt`): Roll = asin(y-Komponente des Kopf-Rechtsvektors). Über Schwelle `fdTiltThr` weich ansteigend (Smoothstep über 12°),
  geglättet (an 2,5/s, aus 4/s); dreht die Ansicht mit `fdTiltSpeed` °/s in Neigungsrichtung.
- Unity: Rig = `XR Origin`; Position/Rotation per Script setzen (nicht die Kamera bewegen).

## 11. Eingabe

### Controller (Quest Touch)
| Aktion | Belegung |
|---|---|
| Antrieb | Trigger (analog, ×0,8) – Alternative zum Summen |
| Lenken | rechter Stick (zusätzlich zum Blick) |
| Ansicht drehen | linker Stick x |
| Springen | A, B (rechts), Y (links) |
| Bremsen | Grip links und/oder rechts (analog) |
| Fliegen | beide Controller > ~0,95–1,25 m auseinander und etwa auf Schulterhöhe (tiefere Hand über Kopf − 0,75 m … −0,5 m) |
| Menü | X (Button 4 links) |

### Hände (`gestures.js` → C#-Klasse portieren)
Eingabe: 25 Gelenke je Hand (WebXR-Reihenfolge: wrist 0, thumb 1–4, index 5–9, middle 10–14, ring 15–19, pinky 20–24) im Rig-Raum + Kopfposition/-richtung.
**Unity XR Hands hat 26 Gelenke** (zusätzlich `Palm`) → eine Index-Zuordnung bauen (WebXR `middleMeta` (10) wird als Handflächen-Mitte genutzt).
- **Gas = Om-/Gyan-Mudra**: Pinch (Daumen–Zeigefingerspitze, 1 − smoothstep(0,015, 0,05 m)) × übrige Finger nicht eingerollt. Eine Hand 60 %, beide 90 %, berühren sich beide Om-Kreise (< 4–10 cm) 100 %.
- **Bremse = Faust**: Einrollen je Finger = |Spitze − Handgelenk| / |Knöchel − Handgelenk| (gestreckt ≈ 2, Faust ≈ 1,1). Eine 50 %, beide 100 %, Fäuste aneinander (< 8–16 cm) = Zusatzdämpfung.
- **Flügel**: beide Hände seitlich angehoben (tiefere Hand 0,62–0,42 m unter Kopfhöhe bis 0,15–0,3 m darüber) und 0,48–0,62 m auseinander (horizontal).
- **Sprung**: beide Hände gleichzeitig mit vy > `fdHandJump` (Standard 1,1 m/s) nach oben, Abstand < 0,45 m, nicht in Flughaltung, 0,8 s Sperre.
- **Lenken**: Winkel der Linie zwischen den Händen (links höher → rechts), Totzone 8°, voll bei 35°, nur in Om- oder Flughaltung; wirkt wie der rechte Stick.
- **Handfläche zum Gesicht + angeschaut** (Quest zeigt dann den System-Button): Pinch dieser Hand zählt nicht als Gas/Lenkfreigabe.
- **Menü**: Pinch auf den Quest-Menübutton über der linken Handfläche (im Web: Button 4 der linken Hand). In Unity über **Meta Aim Hand** (Flag „Menu pressed“) bzw. das Menü-Input der OpenXR-Meta-Hand.
  Solange das Menü offen ist, sind alle Fahrgesten aus.
- Alle Werte geglättet (Gas an 8/s, ab 4/s; Bremse 8/s; Flügel an 6/s, ab 3/s; Lenken 6/s); bei Trackingverlust laufen sie aus.
- Hände sichtbar als dezente Leucht-Sprites (Gelenke 1,1 cm, Spitzen 1,6 cm); Punkt zwischen Daumen und Zeigefinger wird mit dem Gas heller (3–7 cm), Handfläche glüht beim Bremsen (Farbton + 0,5).
- Bekanntes Problem der Web-Version (für Unity von Anfang an richtig machen): Quellen mit Controller-Profil sind **Controller**, auch wenn ein Hand-Skelett mitkommt (SteamVR/Link emuliert Hände aus Controllern).

### Summen (`HumDetector`)
- Mikrofon ohne Echo-/Rauschunterdrückung/AGC. Analyse jeden 2. Frame über 1024 Samples:
  RMS; unter 0,008 → kein Summen. Autokorrelation für 70–500 Hz, Klarheit = bestes c / Energie, Summen wenn > 0,6.
  Tonhöhe log-geglättet (0,7 alt / 0,3 neu). `level` → min(RMS·8, 1), an 0,15, ab 0,05 pro Frame.
- **Farbton**: bei level > 0,1: `u = clamp(ln(pitch/80)/ln(400/80))`, `hue → u·2π` (Rate 1,5/s); sonst zurück zu 0 (Rate 0,15/s).
- Stimmeffekte (Reverb, Echo, Grain Delay, Shimmer, Harmonics; Effekt-Lautstärke, trockene Stimme, Gate) existieren im Web (`VoiceFX`). In Unity ist die Mikrofon-Durchleitung latenzbehaftet → **niedrige Priorität**, ggf. weglassen oder per Audio Mixer.

## 12. Rendering im Detail

Grundfarben (`BASE_GLSL`, sRGB-Werte): `GLOW (0.95, 0.28, 0.75)`, `AUR_LOW (0.55, 0.04, 0.42)`, `AUR_HIGH (0.22, 0.08, 0.62)`, `FOG (0.065, 0.016, 0.07)`.
**Alles** wird per `hueShift(c, hue)` gedreht (YIQ-Rotation, siehe `COLOR_GLSL` in `shaders.js`; JS-Kopie `hueRGB`).

| Element | Umsetzung im Web | Hinweis für Unity |
|---|---|---|
| **Himmel** | Vollbild-Dreieck auf der fernen Ebene (z = w), `LEQUAL`, **nach** Kugeln und Gelände → nur sichtbare Pixel. Aurora-Schleier parallel zu `SHAFT_DIR = normalize(0.35, 1, 0.15)`: Muster nur vom Winkel um diese Achse abhängig (ganzzahlige Frequenzen 5/6/11/21 → nahtlos), nur über dem Horizont bis ~30°, zum Pol ausgeblendet; zum Horizont in den Nebel. Intensität `fdAuroraInt`. | Eigenes Skybox-Shader (Skybox rendert in URP ohnehin nach Opaque). `skyColorLite` = ohne feine 21er-Schicht, Aurora-Anteil × `fdAurRefl` – für Spiegelungen. |
| **Gelände** | Siehe `terrainFS`: zuerst Nebel (Höhennebel `uFogDensity = 0.05`, ab 36–52 m komplett) → vollständig vernebelte Pixel sofort fertig. Fast schwarzer Grund mit Marmorierung, Körnung als Bump (140 m⁻¹, nur < 10 m), Himmels-Spiegelung (Fresnel), Boden-Fresnel in Szenenfarbe, wandernde leuchtende Höhenlinien (unregelmäßig, maskiert, < 30 m), Kugel-Punktlichter (≤ 9, Reichweite 3 m, weich ab 2 m, Kontaktlicht Lambert·0,6 + 0,4, Glanzfleck mit Rauheit `fdSpecRough`), Spuren-Textur. „Peripheral detail“: außerhalb 25–40° vom Blickzentrum des jeweiligen Auges weniger Detail. Dithering. | Opaque, Queue nach den Kugeln. Lichter als globale Arrays (`Shader.SetGlobalVectorArray`), keine Unity-Lichter. Blickzentrum je Auge aus der Stereo-View-Matrix. |
| **Hauptkugel** | Sphere-Mesh (48×24), Fragment-Shader verfolgt die Glasmurmel: nur Vorderseiten (Rückseiten `discard`), Ripples (Antrieb von hinten: `fdRipples`·`ripEnv`, Frequenz `fdRipFreq`; Treffer: bis 2 Wellenpakete `uHitDir/Age/Amp`, Front 3 rad/s, Abklingen `fdRipFade`), Fresnel (Schlick, IOR `fdIOR`), Brechung, 0–3 Schalen mit Julia-Linien (eigene Drehungen `uShellRot[3]`), Innenlicht, Austritt + Hintergrund (`skyColorLite`), Glanzlicht, Fresnel-Saum (`fdBallFresnel`), schwebende Glitzerpunkte (Schale r·1,04, Objektraum), Dithering. Julia-Iterationen 22 → 16 je größer die Kugel im Bild (150–600 px Radius). | Deckend, **zuerst** zeichnen (frühes Z spart Gelände). Uniform-Arrays per MaterialPropertyBlock. |
| **Begleiter** | Gleicher Glas-Shader ohne Schalen, Innenlicht = 1,1 · glow · `fdCompBright`, nur Treffer-Ripples, Glitzer (Dichte 40·r). | Gleiches Material, eigener PropertyBlock je Kugel. |
| **Lichtstrahlen** | Zustandsloses Raster 13 × 13 Zellen à 8 m um den Spieler, Hash: 62 % der Zellen haben einen Strahl (Länge 16–30 m, Breite 1,2–4 m, Achse ≈ SHAFT_DIR). Quads per Vertex-ID, zylindrisch zur Kamera gedreht, additiv. Quer-Profil Gauß × (1 − x²)², oben weich, unten Nähe-Maske 0–3 m über Gelände, Kamera-Ausblendung 3–11 m, je Strahl Ausblendung 21–40 m um die (ungerasterte) Spielerposition (kein Aufpoppen), langsames Pulsieren + Streifen-Noise. Intensität `fdShafts`·4. | `Graphics.RenderPrimitives`/`DrawProcedural` mit `SV_VertexID`, Transparent, ZWrite aus, ZTest an. |
| **Pfad-Partikel** | Ringpuffer 30 000 Punkte (pos, Geburt, Lebenszeit, Farbton, Saat), Dichte `fdTrail` je Meter (nur am Boden), Lebenszeit `fdTrailLife`·(0,7–1,3). Größe 0,011 m, scharf (exp(−9r²) mit sauberem Rand), Glitzern: `tw = 0.4 + 2.4·(0.5 + 0.5·sin(...))¹²`. | **Unity hat keine Point-Sprites** → im Vertex-Shader zu kamerazugewandten Quads aufspannen (6 Vertices je Partikel, `SV_VertexID`), Daten in `GraphicsBuffer`. Nur geänderte Bereiche hochladen. |
| **Splitter/Explosionen** | CPU-Liste (max 4000): Goal-Explosion 160 Stück, Kollision 6–28·`fdSparks`, Landung 10–60·`fdSparks`. Leichte Schwerkraft (4,5 m/s²), Luftdämpfung, bis 2 Abpraller, bleiben liegen und verglimmen (3–10 s). Gleicher Look wie der Pfad. | Gleicher Partikel-Shader. |
| **Umgebungspartikel** | 650·`fdMotes` zustandslose Punkte, weltfest in einem 14-m-Bereich um die Kamera gewrappt, steigen über 5–11 s bis ~2,6 m auf (30 % kleben am Boden), glitzern, wenig Deckkraft, nicht direkt vor dem Auge. | Rein im Vertex-Shader aus der Vertex-ID. |
| **Begleiter-Partikel** | Ringpuffer 1200, steigen mit 0,22 m/s auf, Helligkeit 0,45. | wie Pfad |
| **Warp-Ringe** | Bei Antrieb > 0,12: neuer Ring alle 1/(10·propel) s hinter der Kugel, Lebenszeit 1,6 s, Radius 0,55R + 0,55·Alter, Alpha × 0,22. | Quads, additiv |
| **Ribbon** | Band entlang der Kugelhistorie (Punkt alle 4 cm, `fdRibbon` s lang, max 380), Breite R·0,32·f^0,8, Alpha f^2,2·0,22, Ausblendung vor der Kamera (0,6–2,1 m), zur Kamera gedreht. | Dynamisches Mesh je Frame (Triangle Strip → Liste) |
| **Flügel** | 9 Federn je Seite per Vertex-ID, Kolibri-Schlag ~13/s (`uFlap = 80·t`, Amplitude 0,55·open), Farbton läuft schnell über Federn und Länge (chromatisch), additiv. | Prozedural |
| **Weiche Schnitte** | Ribbon, Ringe, Sprites, Flügel blenden **analytisch** aus, je näher sie dem Gelände (`terrainH`) oder der Hauptkugel kommen (`SOFT_GLSL`) – ohne Tiefentextur. | So beibehalten (Depth-Texture kostet auf Quest). |
| **Spuren im Boden** | Höhen-Textur RGBA16F 512² für 16 m (≈ 3,1 cm/Texel), REPEAT in Weltkoordinaten. Je Update: Ping-Pong-Pass (Abklingen exp(−3·dt/`fdTrackLife`), alles > 6,5 m vom Spieler löschen), dann je Kugel Kapsel-Segment (letzte → aktuelle Position, Breite 0,55·r) mit **BlendOp Max** stempeln (inkl. Kachel-Kopien am Rand). Update jeden 1./2./3. Frame (`fdTrackEvery`). Gelände liest 3 Abtastungen → Normale kippen (~3,5 cm Tiefe), Rille leicht dunkler, Ausblendung 3,9–6,2 m. | Zwei `RenderTexture` (RGHalf/R16F reicht), CommandBuffer vor dem Kamera-Rendering. |
| **Bloom** (optional, aus) | Hellpass mit weichem Knick auf ¼ Auflösung, trennbare Gauß-Unschärfe, je Auge begrenzt. | URP-Bloom über Volume, standardmäßig aus. |
| **Dithering** | `DITHER_GLSL`: ±½/255 (Hash auf Pixelkoordinate). Additive Effekte mit `ditherAdd` (Rauschen ∝ Signal → schwarz bleibt schwarz). | Unbedingt übernehmen, sonst Banding im Dunkeln. |

Draw-Reihenfolge & Zustände: Kugeln (deckend, Z an) → Gelände → Himmel (Z-Test LEQUAL, Z-Write aus, ferne Ebene) → additiv (`ONE, ONE`, Z-Test an, Z-Write aus).

## 13. Audio (`flowsound.js`)

Alles synthetisiert; **je Klang eine eigene Methode/Komponente**, damit später gegen Audiodateien tauschbar. Alles außer Musik **binaural** (HRTF), Hörer = Kopf.
Master: Kompressor (−16 dB, 4:1), Hall (Faltungshall 4,5 s, Abklingen 2,4) als Send.
- **Rollen** (am Auflagepunkt): Rauschen → Bandpass (500 + 1400·s Hz, Q 1,4) + Peak 230 Hz (+9 dB) und Tiefpass (110 + 180·s Hz), amplitudenmoduliert mit der Drehfrequenz v/(2πr); Lautstärke 0,45·s^0,7·grounded (s = v/8).
- **Flügel** (an der Kugel): Dreieck ~40–48 Hz durch Tiefpass 260 Hz + Bandpass-Rauschen 420 Hz, im Schlagtakt amplitudenmoduliert; Lautstärke 0,32·open.
- **Chime** (Goal): pentatonisch (D-Dur-Pentatonik, Grundton D3 146,83 Hz, 1–2 Oktaven höher), Teiltöne 1/2,76/5,4/0,5, 3,2 s Ausklang, mit Hall.
- **Aufprall**: Sinus 120 → 45 Hz in 0,25 s, 0,4 s.
- **Klicken** (Kollision): Sinus 1900–2500 Hz mit Teiltönen 2,32/3,9, 0,35 s, gläsern, mit etwas Hall.
- **Schnurren** je Begleiter: Rauschen (Hochpass 45 Hz, Tiefpass 340 Hz, Q 2) × Brummen 23–28 Hz × Atmen 0,55–0,7 Hz, sanft eingeblendet; beim Entfernen ausblenden und Knoten abbauen. Max. 3 gleichzeitig.
- **Musik** (nicht räumlich): Flächen-Akkorde (je 2 leicht verstimmte Dreiecke, ±7 Cent) I–vi–ii–V alle 8 s, dazu pentatonische Einzeltöne, dichter und heller mit Tempo (Lautstärke 0,25 + 0,95·s, Tiefpass 900 + 3000·s Hz, s = v/7).
- Lautstärken: `fdMusic`, `fdRoll`, `fdSfx` (Goal/Aufprall/Klick/Flügel), `fdPurr`.
- Unity: prozedural per `OnAudioFilterRead` auf AudioSources mit Spatializer (Meta XR Audio) **oder** einmalig Clips vorrendern. Viele gleichzeitige HRTF-Quellen haben im Web Knacken erzeugt → Anzahl begrenzen.

## 14. VR-Menü & Einstellungen

- Menü schwebt über der linken Hand / dem linken Controller, immer zum Kopf gedreht; Akkordeon mit Sektionen; Schalter, Auswahl (◂ zurück / ▸ weiter), Regler; Anzeigezeilen (FPS, Last button).
- Bedienung: Controller = rechter Laser + Trigger; Hände = **Antippen mit der rechten Zeigefingerspitze** (Ebene durchstoßen < 4 mm = Tippen, gedrückt halten + ziehen = Regler, erneut erst nach > 1,5 cm Zurückziehen, Hover bis 6 cm; Menü dann 42 cm breit).
- Öffnen/Schließen: X bzw. Quest-Menü-Pinch links.
- Alle Werte werden gespeichert (außer Supersampling: startet immer mit 150 %).

| Sektion | Schlüssel – Label – Bereich – Standard |
|---|---|
| Voice & Effects | `volume` Effects volume 0–1,5 (0,7) · `dry` Dry voice 0–1,5 (0) · `gateThr` Gate threshold 0,0005–0,02 (0,002) · Effekt-Schalter Reverb (an), Echo, Grain Delay, Shimmer, Harmonics |
| Level | `fdLevel` Level (1 – Rolling Hills) · `fdGoals` Goals 5–80 (30) · `fdCompanion` Companion chance 0–1 (0,35) · `fdMagnet` Companion magnet 0,5–8 (2,5) · `fdCompBright` Companion brightness 0,2–2,5 (1) |
| Camera | `fdCam` POV ↔ third person 0–1 (0,75) · `fdTurn` Turn speed (°/s) 15–150 (60) · `fdTilt` Head tilt turns view (an) · `fdTiltThr` Tilt threshold (°) 2–20 (7) · `fdTiltSpeed` Tilt turn speed (°/s) 10–120 (45) |
| Ball | `fdThrust` Thrust 0,5–12 (4) · `fdFriction` Friction 0,05–1,5 (0,35) · `fdMaxSpeed` Max speed (m/s) 2–20 (9) · `fdIOR` Refraction (IOR) 1–2,2 (1,4) · `fdRough` Roughness 0–1 (0,25) · `fdBallFresnel` Ball fresnel 0–3 (1,2) · `fdSurfGlit` Surface sparkles 0–2 (1) · `fdLayers` Inner layers 0–3 (3) · `fdLayerScale` Inner layer scale 0,3–1,2 (1) · `fdLayerSpin` Inner layer spin 0–2 (1) · `fdRipples` Ripple intensity 0–2 (1) · `fdRipFreq` Ripple frequency 4–36 (14) · `fdRipFade` Ripple fade-out (s) 0,1–4 (0,5) |
| Effects | `fdTrail` Trail density 0–80 (30) · `fdTrailLife` Trail lifetime (s) 3–60 (25) · `fdRings` Warp rings 0–2 (1) · `fdRibbon` Ribbon length (s) 0–4 (1,8) · `fdLines` Glowing ground lines 0–1,5 (0,5) · `fdGrain` Ground grain 0–1 (0,5) · `fdFresnel` Ground fresnel 0–1 (0,4) · `fdSpecRough` Light highlight roughness 0–1 (0,5) · `fdSparks` Collision sparks 0–2 (1) · `fdTracks` Ground tracks 0–2 (1) · `fdTrackLife` Track duration (s) 1–15 (5) · `fdTrackEvery` Track update (every / 2nd / 3rd frame; 2nd) · `fdMotes` Ambient sparkles 0–2 (1) |
| Hands | `fdHandAccel` Hand accel sensitivity 0,5–1,5 (1) · `fdHandSteer` Hand steering sensitivity 0,3–2 (1) · `fdHandJump` Hand jump threshold (m/s) 0,6–2 (1,1) · `fdHandShow` Show hands (an) · Anzeige „Last button“ |
| Atmosphere | `fdAuroraInt` Aurora sky 0–2 (1) · `fdAurRefl` Aurora in reflections 1–4 (2,5) · `fdShafts` Light shafts 0–2 (0,5) · `fdBloom` Bloom (post effect) (aus) · `fdBloomStr` Bloom strength 0–2 (0,7) · `fdBloomSoft` Bloom softness 0–1 (0,5) |
| Audio | `fdMusic` Music volume 0–1,5 (0,7) · `fdRoll` Rolling volume 0–1,5 (0,8) · `fdSfx` Goal sound volume 0–1,5 (0,8) · `fdPurr` Purr volume 0–1,5 (0,8) |
| Display | `superSample` Supersampling (%) 100–300 (150, nicht gespeichert) · `fdFoveation` Foveated rendering 0–1 (0,5) · `fdPeriph` Reduce peripheral detail (an) · `fdFrameRate` Frame rate 72/90/120 Hz (72) · Anzeige „FPS“ (fps / Ziel-Hz · längster Frame · aktiver FFR-Wert) |

## 15. Performance (Erfahrungen aus der Web-Version)

- GPU-gebunden durch Pixel-Shader; CPU (Physik, Partikel, Klang) < 1 ms/Frame. Größter Posten: Gelände-Fragment-Shader, in POV die Murmel.
- Bewährte Maßnahmen (alle übernehmen): Draw-Reihenfolge (Kugeln → Gelände → Himmel), Nebel-Frühausstieg, Lichtreichweite 3 m, Effekte nur in ihrem Sichtbereich, `skyColorLite` für Spiegelungen,
  Julia-LOD, nicht-lineares Gelände-Raster, Peripheral Detail, Spuren nur jeden 2. Frame, Dithering statt höherer Bittiefe.
- Unity-Entsprechungen: Supersampling = `XRSettings.eyeTextureResolutionScale` (Standard 1,5, zur Laufzeit), Foveated Rendering = Meta FFR (`XRDisplaySubsystem.foveatedRenderingLevel` bzw. OVRManager), Bildrate = Meta Display-Frequenz (72/90/120).
  **Kein Render-Ziel-Wechsel mitten im Frame** (sonst wirkt FFR nicht) – Spuren-Textur vor dem Kamera-Rendering aktualisieren.
- FPS-Anzeige im Menü und ein Profiler je Render-Abschnitt (wie `?profile=1`) von Anfang an einbauen; auf dem Gerät mit OVR Metrics Tool / RenderDoc gegenprüfen.

## 16. Fallstricke bei der Portierung

1. **Farbraum** (siehe 4) – sonst stimmt der ganze Look nicht.
2. **Keine Point-Sprites** in Unity/HLSL – alle Punkt-Partikel als Quads.
3. **Stereo Instancing** – jeder Custom-Shader braucht die Makros; „Peripheral detail“ braucht die Blickrichtung des jeweiligen Auges.
4. **GLSL → HLSL**: `mix→lerp`, `fract→frac`, `mod` (Vorzeichen!), `atan(y,x)→atan2(y,x)`, Matrizen sind im Web spaltenweise (`mat3 * v`) → in HLSL `mul(v, M)` bzw. transponieren; `textureLod→SAMPLE_TEXTURE2D_LOD`.
5. **Handedness** (siehe 4) – Yaw-Vorzeichen, Rollrichtung, Kreuzprodukte prüfen.
6. **Frustum-Culling** des mitwandernden Gelände-Meshes und der prozeduralen Draws (große Bounds).
7. **Hände**: XR Hands 26 statt 25 Gelenke; Controller mit emulierten Händen als Controller behandeln.
8. **Audio**: HRTF-Quellen begrenzen; Mikrofon-Berechtigung (RECORD_AUDIO) zur Laufzeit anfragen.
9. **Zeitschritt**: dt auf 0,05 s begrenzen; alle Glättungen sind bildratenunabhängig formuliert – so lassen.
10. Kein MSAA, kein HDR, keine URP-Post-Effekte außer optionalem Bloom.

## 17. Vorgeschlagene Reihenfolge (Meilensteine)

1. Projekt-Setup (Unity 6, URP, OpenXR/Meta, Quest-Build, Linear + sRGB-Korrektur im Shader, MSAA/HDR aus, Single Pass Instanced). Leere Szene läuft mit 72/90/120 Hz.
2. Gelände (Mesh + Shader ohne Effekte) + Himmel + Nebel; Farben gegen Web-Screenshots abgleichen.
3. Kugel-Physik + Kamera-Rig (POV ↔ Third Person, Stick-Drehung) mit Controllern; einfacher Kugel-Shader.
4. Glasmurmel-Shader komplett (Ripples, Schalen, Glitzer, Lichter im Boden).
5. Goals, Begleiter (Physik, Kollisionen, Glas), Partikel (Pfad, Splitter, Umgebung), Ringe, Ribbon, Lichtstrahlen.
6. Sprung, Flug, Flügel; Spuren im Boden.
7. Summen (Mikrofon, Tonhöhe → Farbton, Schub) und Klang (alle Methoden, HRTF).
8. VR-Menü mit allen Einstellungen (Laser + Fingertippen), Speicherung.
9. Hände (Gesten-Port, Menü-Pinch, Hand-Sprites), Kopfneigung.
10. Performance-Pass (FFR, Peripheral Detail, Profiler, Messung auf dem Gerät) und optionaler Bloom.

Abnahme je Meilenstein: Seite-an-Seite-Vergleich mit der Web-Version auf der Quest (gleiche Einstellungen), stabile Zielbildrate.

## 18. Offene Punkte (vor dem Start mit dem Nutzer klären)

- Verteilung: Meta Horizon Store / App Lab oder nur Sideload?
- Meta XR SDK (OVR) oder rein Unity OpenXR + XR Hands? (Empfehlung: OpenXR + Meta-Features, OVR nur wo nötig.)
- Stimmeffekte (Reverb/Echo/… auf die eigene Stimme) übernehmen oder weglassen?
- Soll die Unity-Version die Web-Version ersetzen, oder bleiben beide parallel (dann Einstellungen/Look synchron halten)?
