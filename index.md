---
layout: default
---

<header class="hero">
<h1>Quentin Petit</h1>
<p class="headline">Senior Unity developer · Virtual and augmented reality</p>
<p class="summary">12 years of real-time 3D development in virtual and augmented reality, mostly with Unity and C#: research (Inria, INSA Rennes, CNRS), video games and medical software.</p>
<p><a class="button" href="https://www.linkedin.com/in/quentin-petit-irvr">LinkedIn</a></p>
</header>

# Avatar Medical (2024-2026)

Senior Unity developer, Saint-Malo. Avatar Medical Vision turns CT and MRI scans into interactive 3D models that surgeons use to plan operations, on a screen, in VR or on a glasses-free 3D display. It is a class II medical device, FDA-cleared and CE-marked, built with Unity and C#/.NET.

<div class="media cols-2">
{% include youtube_split.html id="F0SCcl3dvb4" %}
{% include youtube_split.html id="6iptqyVabHo" %}
</div>

*Eonis Vision, and an aortic dissection case rendered in Avatar Medical Vision, from [Avatar Medical's YouTube channel](https://www.youtube.com/channel/UCF7PNOgPJH6-Y_qPf-9Q1jg).*

- **Lead developer** of Avatar Medical Vision, the company's flagship product, and member of its steering group. I ran the release process for 10 official releases, including the major 2.0 version.
- **Glasses-free 3D:** I built the first Leia SDK prototype, then the patient consultation mode, where a second screen mirrors the 3D view for the patient. The consultation mode is part of Eonis Vision, the Avatar Medical and Barco solution named a [CES Innovation Awards 2026 Honoree](https://www.ces.tech/ces-innovation-awards/2026/eonis-vision/) ([Barco press release](https://www.barco.com/en/news/press-releases/2026/eonis-vision-3d-ces-2026-innovation-award)). Co-inventor of the related US patent [US 12,605,062 B1](https://patents.google.com/patent/US12605062B1/en).
- **Internationalisation:** designed and built the French/English internationalisation of the interface.
- **Regulated maintenance:** over 100 bugs fixed, quality non-conformities handled, changes in answer to FDA requests.
- **Augmented reality on Magic Leap 2:** built a sensor recorder end to end (cameras, depth, IMU, head pose) and its Python viewer; implemented ArUco marker tracking and live angle guidance for a shoulder surgery demo.
- **AI-assisted development:** created Claude Code skills, one of which takes a Jira ticket to a tested draft pull request.

# Sentry Games (2022-2024)

Software engineer in a video game studio, Rennes. Unity and C#.

## Cellyon: Boss Confrontation

Multiplayer game released on Steam in 2022 (Unity, Steam SDK, PlayFab), finalised with the team. I implemented the expedition mode, fixed many multiplayer bugs and built test tools (automated tests, several local sessions on one PC).

<div class="media">
{% include youtube.html id="G31gYzE3mIs" %}
</div>

<div class="media steam">
<iframe src="https://store.steampowered.com/widget/802120/" title="Steam store page" width="646" height="190" loading="lazy"></iframe>
</div>

## Game prototypes: OBEC and Aurore

I led the architecture of these prototypes, did much of the URP post-processing and the outline effects, and set up the Visual Scripting scenario system.

<div class="media">
{% include youtube.html id="TbaZRU2NFK0" %}
</div>

<div class="media steam">
<iframe src="https://store.steampowered.com/widget/2689450/" title="Steam store page" width="646" height="190" loading="lazy"></iframe>
</div>

## Contract work

Development for other studios.

# Simango (2020-2021)

Unity 3D developer, Rennes. Simango, a Rennes startup, trains healthcare staff with virtual reality, serious games and mobile learning.

## VR training app

Simango's first virtual reality app for healthcare staff (Oculus Go, Pico G2). I did a large share of its development and redesigned its interface.

<div class="media cols-2">
<a href="assets/images/simango/vr-demo-headset.jpg"><img src="assets/images/simango/vr-demo-headset.jpg" alt="Simango VR training on a headset, with the in-headset view" loading="lazy"></a>
<a href="assets/images/simango/vr-care-scenario.jpg"><img src="assets/images/simango/vr-care-scenario.jpg" alt="Simango VR training: care scenario in a patient room, with a timer" loading="lazy"></a>
</div>

## SimangoMobile

Simango's first mobile app, a free training on COVID-19 testing for care assistants, first-aiders, firefighters and health students, available since July 2020 and validated by the ANFH ([Maddyness](https://www.maddyness.com/2021/04/29/simango-formation-sante-realite-virtuelle/)).

<div class="media cols-2">
<a href="assets/images/simango/simangomobile-swab.png"><img src="assets/images/simango/simangomobile-swab.png" alt="SimangoMobile: nasopharyngeal swab training in 3D" loading="lazy"></a>
<a href="assets/images/simango/simangomobile-phone.png"><img src="assets/images/simango/simangomobile-phone.png" alt="SimangoMobile home screen on a phone" loading="lazy"></a>
</div>

## ANFH project

Trainings co-created with the ANFH, the French association for the continuing training of hospital staff:

- **Annual appraisal interview (entretien professionnel):** a serious game in the ANFH mobile app that prepares hospital staff for their interview, and two short modules for appraisers on the ANFH e-learning platform ([Simango news, archived](https://web.archive.org/web/20210712130226/https://simango.fr/actualites/formation-entretien-professionnel/)).
- **Antigen test:** a free training for ANFH members, made with ANFH PACA and the regional health agency ARS PACA, and validated by the French Society for Microbiology ([Simango news, archived](https://web.archive.org/web/20210422142539/https://simango.fr/actualites/nouvelle-formation-test-antigenique-proposee-par-lanfh-et-simango/)).

<div class="media cols-2">
<a href="assets/images/simango/anfh-hospital.jpg"><img src="assets/images/simango/anfh-hospital.jpg" alt="Appraisal interview serious game: the hospital floor to explore" loading="lazy"></a>
<a href="assets/images/simango/anfh-report.jpg"><img src="assets/images/simango/anfh-report.jpg" alt="Appraisal interview serious game: discovering the interview report form" loading="lazy"></a>
</div>

Both mobile apps are cross-platform (Web, Android, iOS) and compatible with SCORM learning platforms. I designed and built many custom Visual Scripting nodes for them, and set up GitLab CI to speed up production.

*Images: Simango (2020-2021), most of them from its archived website (Internet Archive).*

# Personal project (2019)

## TimeframeUI: a performance monitor for Unity

A free, open-source (MIT) Unity asset, published on the Asset Store in December 2019. It shows frame time and frame rate in an on-screen table and a live graph. [GitLab](https://gitlab.com/TermWay/TimeframeUI) · [Asset Store](https://assetstore.unity.com/packages/tools/gui/timeframeui-156810) · [WebGL demo](https://termway.gitlab.io/TimeframeUI/)

- **Statistics:** current, average, minimum, maximum and percentiles over a configurable window of frames, in milliseconds and frames per second. Each statistic can be drawn on the graph as a line or as bars, in its own colour.
- **Lightweight:** the graph is a small texture with one column updated per frame, so the monitor itself stays cheap to render.
- **Easy to add:** one component, or one entry in the GameObject > UI menu, with a custom inspector. It also ships as a single C# file to drop into any project.
- **Broad compatibility:** tested on Unity 5.6, 2017.4 LTS, 2018.4 LTS and 2019.2.
- **Unit tests:** 24 tests cover the statistics code.
- **Continuous integration:** I built a reusable [GitLab CI template for Unity](https://gitlab.com/TermWay/CiTemplateUnity3D), starting from gableroux's open-source Docker images. On every push it builds the project with four Unity versions and for Windows, Linux, macOS and WebGL, runs the tests, packages the .unitypackage and the single-file version, and publishes the WebGL demo and the downloads on GitLab Pages.

<div class="media cols-2">
{% include youtube_split.html id="z3vvzFiFVWQ" %}
{% include youtube_split.html id="ssvVOzirybI" %}
{% include driveimg_split.html id="1Dd4isPZQTyOde7VmWxZv6inKEJhq8xpY" %}
{% include driveimg_split.html id="16OG4R2qZPqSa-vNKXZbw-jqmGZytSj2F" %}
</div>

# VR research engineer, IRISA (2013-2019)

## Scale1 demonstrators

<div class="media cols-2">
{% include youtube_split.html id="wZB0sykyQOs" %}
{% include driveimg_split.html id="1limmtD05mGNOEZSGi9BBh2gsVHagySnt" %}
{% include driveimg_split.html id="1zywkCrqkB_MlgsRDlPsi-X0E2o7CH_Hv" %}
{% include driveimg_split.html id="11iEiAzNdWOvOt-0Jogu0cvJVWFdvmWzx" %}
</div>

## Immersia demonstrators

Technologies: Unity3D, MiddleVR, VRPN

### Point Cloud

[Interactive and Immersive Tools for Point Clouds in Archaeology](https://hal.inria.fr/hal-02272912v1)

<div class="media">
<iframe src="https://player.vimeo.com/video/349679831" title="Point cloud tools in an immersive room (Vimeo)" width="860" height="484" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
</div>

<div class="media cols-2">
{% include driveimg_split.html id="1MXRMogUXrQ4BuFiU76UUYd0T9pl3nbKo" %}
{% include driveimg_split.html id="1zp_uu4zNIC1RmX4dBI-PUJRhjFlSVbPy" %}
{% include driveimg_split.html id="1vrxBlTfU38MwoU3f0JW0ugS8Fm-COl3R" %}
{% include driveimg_split.html id="1Y8vtXKV0vB1aDrRVK5eH1xTagPm9X2i6" %}
</div>

### SOFA Physic

<div class="media">
{% include youtube.html id="jtb7_JiVBKA" %}
</div>

### Collaborative prototype

<div class="media cols-3">
{% include youtube.html id="HJuKv9p5qzA" width="284" height="160" %}
{% include youtube.html id="r4uQLnPUGaY" width="284" height="160" %}
{% include youtube.html id="gsk7a_juSEI" width="284" height="160" %}
</div>

### Bateau de la Compagnie des Indes

[An Immersive Virtual Sailing on the 18th-Century Ship Le Boullongne](https://hal.archives-ouvertes.fr/hal-01218209)

<div class="media cols-2">
{% include youtube_split.html id="8bmUSgMTxX8" %}
{% include youtube_split.html id="q5U3FDyXLtY" %}
{% include driveimg_split.html id="1D2r4UvxQGL6LGTXTZdNBPs6XOAvq78_S" %}
{% include driveimg_split.html id="1ODesL1K569H9I3r5_q8rF2N4CvTWi5hs" %}
</div>

### Villa Gallo Romaine

[Touching and interacting with inaccessible cultural heritage](https://hal.archives-ouvertes.fr/hal-01218223)

<div class="media">
{% include youtube.html id="ynrYQviRa7c" %}
</div>

### Remire

[3D reconstitution of the loyola sugar plantation and virtual reality applications](https://hal.inria.fr/hal-01244849/)

<div class="media cols-2">
{% include youtube_split.html id="r7KA88dQ_Sk" %}
{% include driveimg_split.html id="1EWo-zsK5n-INQXbujjgpzWNn2ywFcY0m" %}
</div>

### Wreck

[Study of a wreck in foreshore context](https://www.researchgate.net/publication/276121839_STUDY_OF_A_WRECK_IN_FORESHORE_CONTEXT)

<div class="media cols-2">
{% include driveimg_split.html id="18VrNHYaKP-BXGPjF04roDqkJYSn81SPE" %}
{% include driveimg_split.html id="10hQX-22w4AJG62YxNy0al2nGQvMhrvMj" %}
</div>

### Foot

<div class="media">
{% include youtube.html id="_J0AASgLoW4" %}
</div>

### Rugby

<div class="media">
{% include youtube.html id="AjVWA8sq42A" %}
</div>

### Jonque

<div class="media cols-2">
{% include driveimg_split.html id="1bO6-VLorQP3xmn9Vr-lInO_GIkM7bPLc" %}
{% include driveimg_split.html id="1KHqFrCNV3PGGisNvcvgckEAVnTYNRhaP" %}
</div>

### Cairn

<div class="media cols-2">
{% include driveimg_split.html id="1LVnLi4gEpxwyXamyHF796_g0PsCaDa-k" %}
{% include driveimg_split.html id="13_rvUKz3M5yt7gv9A6N7cwYaXkpo60HB" %}
</div>

### Temple de Mars

<div class="media cols-2">
{% include driveimg_split.html id="1WqJU6YupVN_qkGRCu4atrZpXHTCo6E8d" %}
{% include driveimg_split.html id="1JeBB3tTtGwIGxrbk3QZihpI3Fu2xu_HA" %}
</div>

### Other

<div class="media cols-2">
{% include driveimg_split.html id="12-zDrGB39nPgKA_tNkl-5mQrSSMgk9Wg" %}
{% include driveimg_split.html id="1U1XOe3XB4HvJu4UhYCxoMovmkLlIl2eh" %}
</div>

## Other demonstrators

### HoloLens experimentation

[Evaluation of a Mixed Reality based Method for Archaeological Excavation Support](https://hal.inria.fr/hal-02272910)

<div class="media cols-2">
{% include youtube_split.html id="ArNBNgJZQBo" %}
{% include youtube_split.html id="LURfvkySTh8" %}
</div>

### ZSpace Urn Viewer

<div class="media">
{% include youtube.html id="OcIfDgIKQoQ" %}
</div>

### Projective AR

Supervisor for a student project. [A digital introspection of a mummy cat](https://hal.archives-ouvertes.fr/hal-01875690)

<div class="media">
{% include youtube.html id="bxCVLn77rFU" %}
</div>

# Student (2008-2013)

## Block3D (2013)

Continuation of the previous student project: integration of the game into Immersia using OpenMASK, Ogre3D, Bullet and VRPN.

<div class="media cols-2">
{% include driveimg_split.html id="1lImBm1-ZOl7Hi7Bh8oUaAyNJKR9v1Hsb" %}
{% include driveimg_split.html id="1Cg5d_kmoIMc7jaSV1DdTkBiPzSsQNaUZ" %}
{% include driveimg_split.html id="14b4is7Hf_d5p3yEOHpC6akDj9FiUZir0" %}
{% include driveimg_split.html id="1DA0oYOkCB-JvHc7uqHPVhrYJGyfQ1EUb" %}
</div>

## Block3D (2012)

Student project: a multiplayer game using Ogre3D, PhysX, OpenAL, VRPN, WiiUse.

<div class="media cols-2">
{% include youtube_split.html id="PsHWkXtoFhI" %}
{% include youtube_split.html id="vyk8kdfjWas" %}
{% include driveimg_split.html id="1jPYnSLRmANztQNtdVhmYRL0dpIFtrwlD" %}
{% include driveimg_split.html id="1zEGLCUGMrqlqNpnGf6n72OiQCzIawvWO" %}
</div>

## Minesweeper (2009)

Personal project: a minesweeper game with an anime art style, in Java Swing.

<div class="media cols-2">
{% include youtube_split.html id="8oI1J0JHiOw" %}
{% include driveimg_split.html id="1tqK2OadA3os09fQ5ao_1BDnVE8bVrmqg" %}
{% include driveimg_split.html id="1X998uEPHWHOVBhLtJyrLmlUAZ3iahWOA" %}
{% include driveimg_split.html id="1oiuyVQyRfsaVWqANNlSZDwdwC8TUWXa8" %}
</div>
