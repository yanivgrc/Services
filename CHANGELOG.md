# Changelog — GRC·LABS

All notable changes to grc-labs.com. Newest first.

> Release rule (cache-busting): on every release, bump the `?v=` query on every
> local CSS/JS reference across all pages (index, credentials, changelog, terms)
> to the new version — e.g. `assets/css/styles.css?v=1.6.4`. This prevents new
> HTML from loading against stale cached CSS/JS. See BRIEF.md and the
> grc-changelog skill.

## v1.81 — 2026-12-22

### Added
- Links to the privacy policy and the accessibility statement at the bottom of every page (they live on live.grc-labs.com).

## v1.80 — 2026-12-19

### Fixed
- The containment mark on the home page now shows as a still image when the browser has no WebGL, instead of leaving an empty space.
- With reduced motion on, the mark no longer disappears when the window is resized or the fonts finish loading.

## v1.79 — 2026-11-21

### Changed
- The screensaver on the home page now starts after 26 seconds of idle (was 45).

## v1.78 — 2026-11-20

### Changed
- On the home page, removed the certification line (CISSP · CISM · ISO 27001 LA · DPO); the credentials stay on their own page.
- The screensaver on the digital business card (/yaniv) and on the Credentials page now starts after 18 seconds of idle (was 24).

## v1.77 — 2026-11-20

### Changed
- On the home page's screensaver, the GRC·LABS slide no longer carries Hebrew text: no Hebrew lines, and the rights line reads in English.

## v1.76 — 2026-11-20

### Changed
- The home page now runs the screensaver of the ARETZ portal (earth.grc-labs.com): the matrix rain, the figures that grow from a rule, the engines, the menorah and the GRC slide, which shows this site's version. The tmux-style screensaver that ran here moved to the digital business card at /yaniv; the Credentials page keeps it.

## v1.75 — 2026-11-17

### Privacy
- Reworked the digital business card for privacy: it now shows the portrait, a contact-form button, the full credentials list and the ARETZ portal link. The downloadable contact file, LinkedIn and website buttons were removed; personal contact details are shared only in person.

## v1.74 — 2026-11-17

### Privacy
- On the digital business card, removed the phone number, email address and coupon. Contact now goes through the site's contact form; the saved contact holds only public details.

## v1.73 — 2026-11-17

### Added
- Added a digital business card at grc-labs.com/yaniv — save the contact, open LinkedIn and credentials, scan or download a QR code, share to WhatsApp, and claim a personal coupon for the ARETZ lomda portal. It can be added to a phone's home screen and works offline.

## v1.72 — 2026-11-03

### Changed
- On the Credentials page, the BA in Cyber Management from Bar-Ilan University moved from "In progress" to "Active & held" — the degree has been awarded.

## v1.71 — 2026-10-15

### Changed
- Relit the home-page containment mark from outside. Two sources in space now shape it: a cool-white key light anchored to the GRC·LABS wordmark — so the side nearest the name reads bright and the far side falls into shadow — and a faint green bounce from the opposite side that reveals the shadow face without flooding it. On phones the body is lifted a little so it still reads on small, bright screens.
- Made the home-page mark larger — about half again its previous size.

## v1.70 — 2026-10-15

### Changed
- Relit the home-page containment mark. The body is now a dark, matte solid modeled by a single external key light — each face sweeps from white to near-black as it turns — while the hollow core is lit from within, a bright chamber seen through the openings. Dropped the soft outer glow; the light now stops at the rim.

## v1.69 — 2026-10-15

### Fixed
- Smoothed the home-page mark's cavity rim: the circles where the hollow cuts each face looked jagged and lumpy, with a dark uneven ring. The rim is now beveled to match the edges and rendered with exact normals, a sub-pixel surface fit, and adaptive anti-aliasing on the internal edges (eased off automatically on low-end devices).

## v1.68 — 2026-10-15

### Changed
- The home-page containment mark now floats in space — the same free tumble as the screensaver's mark, with a slow drift and bob. A cool-white light burns inside its hollow core; a distant green source rims only the edges and glints as it turns past.
- Sharpened the mark's outlines and smoothed its rendering — anti-aliased and crisp at any screen size or pixel density — and locked the motion to real time so it runs at the same speed on any display.

## v1.67 — 2026-10-06

### Fixed
- On the Credentials page, moved the "Verified by Credly" tag onto its own line below the meta, so the CISSP and CISM titles use the full card width and wrap like the other cards.

## v1.66 — 2026-10-05

### Changed
- On the Credentials page, the whole CISSP and CISM cards are now the verification link (not just a label), with a "Verified by Credly" tag that fills on hover, a clear hover/focus state and an aria-label. Added a "last updated" date under the page subtitle.

## v1.65 — 2026-10-05

### Added
- The idle screensaver now runs on the Credentials page too, with four new scenes across both pages: an x509 chain-of-trust build, a MITRE ATT&CK kill chain that contains each stage, an AI prompt-injection blocked by a TAISE-aligned guardrail, and a privacy-law (Amendment 13) compliance diff. On Credentials it opens with the chain and a credentials "brain" that verifies each certification.

### Changed
- Made the screensaver page-aware (it reads `<body data-saver>`) and switched its asset paths to absolute so it works from any page.

## v1.64 — 2026-10-05

### Changed
- Reworked the Credentials page into clean, uniform text cards that align to equal height; CISSP and CISM now carry a small "Verify ↗" link to their badge verification page. Removed the badge images — no third-party logos are used.

### Fixed
- Cache-busted every local stylesheet and script reference (`?v=…`, bumped per release) so a new page version can no longer load against stale CSS/JS.

## v1.63 — 2026-10-05

### Changed
- On the Credentials page, the CISSP and CISM cards now carry their official digital badges and link straight to each badge's verification page (badge art stored locally, never hotlinked). The Technion credential is now named "Information Security Managers Program (CISO10)".

### Removed
- Dropped the separate QR-code verification block on the Credentials page — the badge cards now cover verification.

## v1.62 — 2026-10-05

### Changed
- On the Credentials page, each verification QR code is now clickable too — it opens the badge's verification page in a new tab (no third-party scripts or images). Scanning still works.

## v1.61 — 2026-10-05

### Added
- A dedicated Credentials page — every certification in plain text (CISSP, CISM, ISO 27001 Lead Auditor, DPO, and more), with two QR codes for independent verification. Reachable from the footer.
- The containment mark has motion again: a slow idle turn that leans toward your cursor, a phosphor-green scan line passing over it every few seconds, and a short assemble as the page loads. Still static for anyone who prefers reduced motion.
- A quiet line of credentials now sits under the buttons on the home card.

### Changed
- Version history moved off the home page. The footer dropped its version chip and now links quietly to Credentials and Release notes.

### Privacy
- Removed the hotlinked certification badge images and their external links. Verification is by QR only — the verification addresses appear nowhere in the page's text or markup.

## v1.60 — 2026-07-19

### Changed
- The home page is now a single centred, responsive card — the wordmark, the rotating containment mark, the tagline and a short pitch. The rest of the site is tucked out of sight.
- The mark is larger and stands on its own now, in plain white instead of drifting between white and green.

## v1.59 — 2026-07-12

### Added
- There is now a way to reach us that isn't LinkedIn. The contact section carries a second action beside the LinkedIn handle — "send us a message" — opening the secure contact form at live.grc-labs.com/contact. Until now the only route to a human ran through a LinkedIn account, which is a poor thing to require of someone who simply wants to write to us. The top navigation already points at this section, so the new route inherits an entry point from the masthead for free. No email address appears anywhere on the site — the form emails us; the address stays a server-side secret.

### Fixed
- The version chip in the footer had gone stale: it read v1.57 while the site was on v1.58.

## v1.58 — 2026-07-03

### Changed
- The letters at the mark's corners now take the mark's own green, in a lighter hand — and they've stopped drifting through noise. Every set that surfaces now is a real one.

## v1.57 — 2026-07-03

### Changed
- The letters at the mark's corners now sit inside the form, resting on its faces rather than floating past the tips, and all four read at the same clean brightness.

## v1.56 — 2026-07-03

### Added
- The four corners of the containment mark now carry letters in the breach scene — mostly drifting, but every so often they settle, all four at once, into something that isn't random. Worth watching for.

### Changed
- The pencil sketches behind the page are lighter now — a finer line, softer on the paper, with every face of the mark outlined, not just its silhouette.

## v1.55 — 2026-07-03

### Added
- Hand-drawn pencil sketches of the containment mark now float behind the page — the real 3D mark, rendered and traced into pencil from several angles, each showing the carved inner cavity and where the sphere cuts through the faces. The drawing becomes the model. Desktop only; mirrors in Hebrew.

### Changed
- The hero mark is now lit from the upper left, in the direction of the eyebrow — as if the tagline itself casts the light.
- The red cipher letters now hold completely still where they appear and fade out in place, in the rain and in the shape scenes alike — no drifting.

## v1.54 — 2026-07-02

### Changed
- The hero mark's colour breathe is back to a gentle white-to-green fade — dropped the amber and the third-colour lighting.
- The red letters now hold still in a fixed cell and fade out where they sit, exactly like every other character — no more drifting.

## v1.53 — 2026-07-02

### Changed
- The red letters in the screensaver now flow with the rain instead of sitting still — plain red, no glow, streaming down a column like every other character, one at a time and in order.
- A red letter can now also drift through the shape scenes, not just the rain — same hidden sequence, more places to catch it.

## v1.52 — 2026-07-02

### Changed
- The hero mark is now lit from three sides — amber toward the eyebrow, green toward the LABS wordmark, white filling the rest — so each face catches its own colour as it turns.
- Both marks turn more slowly now — hero and screensaver alike. We're not rushing anywhere.

### Removed
- Dropped the "save your seat" line from the challenge — the section speaks for itself.

## v1.51 — 2026-07-02

### Added
- The version number and date now sit in the footer, linked to the version history.
- The hero mark now breathes through colour — a slow, gentle fade between white, phosphor-green and a deep lab green.

### Changed
- The screensaver's containment mark now tumbles upward as it spins, matching the hero mark — no longer a flat nod.
- Rebalanced the screensaver rotation so every visualization gets screen time — the shape scenes surface far more often, the "brain" window a little less.

## v1.50 — 2026-07-02

### Added
- A status note on the challenge: the first puzzle is delayed — still cooking. Several tracks are in the build, and a registration gate stands between you and it.
- Something new hides in the rain. It's red. That's all you get.

### Changed
- The hero mark now rolls continuously upward as it spins — a full tumble, not a nod.
- The challenge cipher was replaced. The old one expired; the new one runs deeper.
- Screensaver pacing: each scene holds a touch longer, the matrix curtains breathe more, and the saver now arrives after 24 seconds of idle (was 30).
- The planted Hebrew lines surface a little more often.

## v1.49 — 2026-06-14

### Changed
- The screensaver's containment mark now tilts up and down as it spins — the same gentle tumble as the hero mark, no longer a flat turn.
- The screensaver's audio scene is now an RTL-SDR style radio scope — a live FFT spectrum over a scrolling deep-ASCII waterfall, with carriers descending through the noise floor as the receiver demodulates the slogan.
- Smoothed the matrix transition to one calm, steady fall throughout — no surge or bump as it fills and settles.
- Thinned the glowing green line that sweeps each scene into view.

## v1.48 — 2026-06-14

### Changed
- The hero mark's up/down tilt is now clearly visible — a deeper nod as it spins, so it reads as a real tumble rather than a flat turn.
- The screensaver's audio scene is now a speech-shaped transmission waveform that decodes the slogan, "Tailored Information Security," word by word as the playhead sweeps across it — modeled on a real voice signal, like the Voyager record, rather than an analyzer.

### Removed
- Dropped the phyllotaxis (golden-angle spiral) pattern from the screensaver's shape rotation.

## v1.47 — 2026-06-14

### Changed
- The containment mark now spins at full speed in the screensaver — a real, continuous turn — and holds on screen longer so the shape reads.
- The hero mark keeps its slow spin but now also tilts gently up and down as it turns, so it tumbles softly instead of rotating flat.
- The screensaver's audio scene is now a full ASCII analyzer — an oscilloscope, a peak-hold spectrum with dB and frequency scales, and L/R VU meters — instead of a single waveform.
- Refreshed Voyager 1's live telemetry — ~16.9 km/s (~60,700 km/h), ~25.4 billion km / ~170 AU from Earth, and a ~23.5-hour one-way signal time.

## v1.46 — 2026-06-13

### Changed
- The containment mark now spins slowly — a gentle, graceful turn on its fixed tilt — in the hero and the screensaver.
- The screensaver opens on the full GRC·LABS logo lockup — the rotating mark in deep ASCII with the wordmark beneath it — instead of the flat ASCII wordmark.
- The screensaver's Hebrew contact line is now just "צור קשר".

### Removed
- The plain sphere (a fully-round ball) and the menorah are gone from the screensaver rotation — the matrix takes their slots.

## v1.45 — 2026-06-13

### Changed
- The screensaver now waits 30 seconds of idle before it fires (was 9) — time to read the page first.
- The hero containment mark now matches the screensaver's BREACH proportions exactly — a larger tetrahedron around the same cavity, so the carved-out ball reads a little smaller and more contained.

## v1.44 — 2026-06-13

### Changed
- The containment mark now reads in full GRC·LABS green and spins — a faster, continuous turn on a steady tilt — in the hero and as the BREACH mark in the screensaver, instead of a gentle rotation.
- The screensaver matrix is slower and calmer throughout — gentler streams and softer transition pacing — and its letters always stay normal weight, never bold.
- Straight out of the first slow matrix, the screensaver now opens on the GRC·LABS logo rendered in ASCII.
- Once the "brain" window splits, it now always splits all the way into three panes — focus, net and a live 3D render — never just a single side pane.
- The Voyager scene now carries live telemetry — speed and distance from Earth — with the distance ticking up as it travels.
- Tidied the Hebrew (kept ready behind the hidden language toggle) — the Labs note no longer lists the retired projects, and the footer now carries a company-only Hebrew copyright line.

## v1.43 — 2026-06-12

### Added
- A Terms & Conditions page for the challenge (`/terms`) — plain-language rules, bilingual, linked from the Challenge section and the footer. A working draft, pending final review.

### Changed
- The Challenge now invites you to "hit it and save your seat with us," carries its ownership line (© GRC·LABS — our challenge), and points to the terms.

## v1.42 — 2026-06-12

### Changed
- The matrix rain is calmer — softer heads and dimmer, partially-faded trails, instead of brightly highlighted letters.
- The Challenge keeps its mystery — a fresh encoded teaser sits behind the "first one's free" hint, waiting to be decoded.

## v1.41 — 2026-06-12

### Added
- A new screensaver mode — **BREACH** — the GRC·LABS containment mark rendered full-screen as phosphor-green ASCII: an epoxy tetrahedron with a spherical cavity carved out of it, raymarched and turning slowly at fixed parameters. It takes the place of the ASCII-portrait mode in the rotation.

### Changed
- The hero logo's body carries more green, and the mark now fades in only after the wordmark's decrypt animation settles — so it no longer jitters beside the shifting letters.

## v1.40 — 2026-06-12

### Changed
- GRC·LABS now presents as a company. The hero leads with what the company does — taking what you run and rebuilding it into the version you've pictured, across several disciplines at once, for design and prototyping that's quiet, efficient and innovative — and drops the personal "working CISO / 20+ years" framing.
- Copyright is now the company's alone — "© 2026 GRC·LABS — all rights reserved" in the footer, the screensaver and the source headers.
- Added a quiet note in contact: the team is growing (hiring soon).

## v1.39 — 2026-06-12

### Changed
- The Labs section's project files were taken down while the work is reorganized — a "coming soon" placeholder stands in their place.
- The Challenge is paused with an "update soon — to be continued" note; its terms & conditions are in preparation.
- The screensaver now shows a large GRC·LABS logo lockup — the containment mark beside the wordmark — with an "© GRC·LABS — all rights reserved" line. (Copyright notices are also carried in the source headers.)

## v1.38 — 2026-06-12

### Changed
- The containment mark now sits to the right of the GRC·LABS wordmark and is scaled to match the wordmark's size.

### Fixed
- The first entrance no longer has a matrix-to-matrix seam — the rain now pours in from the top straight into one longer hold, instead of a separate cascade phase handing off to the hold.

## v1.37 — 2026-06-12

### Changed
- The containment mark is now embedded inline with the GRC·LABS wordmark in the hero — sized in proportion to the text and set right beside it, a proper logo lockup instead of a separate framed panel.
- The portrait and CISSP/CISM credentials moved into the contact section, kept in their original framing (SUBJECT // Y.DADON · CEO).
- The screensaver's tetrahedron is now the GRC·LABS mark itself — the containment shape (a rounded tetrahedron carved by a wax-sphere cavity) raymarched into ASCII and floated beside the GRC·LABS wordmark on the matrix, with no surrounding chrome. Its spin and ASCII density drift over time.

## v1.36 — 2026-06-12

### Changed
- New GRC·LABS mark — a live "containment" logo (an epoxy tetrahedron with a hollow cavity, raymarched in WebGL) now leads the hero, putting the practice front and centre instead of a portrait.
- Moved the portrait and the CISSP/CISM credentials down into the contact section — the site leads with the organization, not the person.

## v1.35 — 2026-06-12

### Changed
- The screensaver now enters elegantly — the matrix pours in from the top and fills down the screen, instead of appearing everywhere at once.
- A new terminal window now opens like a real session: the cursor blinks at the prompt for a beat before the command types in.
- Split panes keep their font size — the text no longer shrinks when the window splits.

## v1.34 — 2026-06-12

### Changed
- The matrix exit now recedes as a single downward curtain with a glowing leading edge, revealing the next scene from the top down — it flows with the fall instead of breaking up.
- Denser ASCII — finer matrix columns and a higher-resolution portrait.

## v1.33 — 2026-06-12

### Changed
- The matrix moment now fills the whole screen — it covers the tmux bar (no bare green line) and recedes to bring the bar back together with the next scene, so every scene truly passes through the matrix.
- Fixed the remaining jump between scenes: each transition now crossfades in from an already-full curtain instead of building up from empty.
- Gave the fall a pulse — it accelerates as it sweeps in, settles to a calm during the hold, then accelerates away as it drains.

## v1.32 — 2026-06-12

### Changed
- Unified every scene transition into a single, smooth move — the scene crossfades into the full matrix, the matrix holds, then drains straight down to reveal the next scene in place. Dropped the sliding "rise" so nothing jumps; every transition now reads the same as the first entrance.

## v1.31 — 2026-06-12

### Changed
- The matrix now holds as a full-screen moment between scenes — a randomized 2–6 seconds — and the first entrance holds for 5 seconds.

## v1.30 — 2026-06-12

### Changed
- The ASCII portrait is rebuilt from Hebrew letters, with the studio background keyed away so only the subject remains; it now lingers on screen instead of flashing past.
- The matrix is now one persistent layer shared by every scene and every transition — it never resets or pops. Scenes coalesce out of it and dissolve back into it, the between-scene wipe is the same rain continuing, and it fades in and fully drains rather than cutting off mid-transition.
- Behind a formed shape (the portrait, the wordmark) the matrix now recedes, so the shape reads cleanly.

## v1.29 — 2026-06-12

### Changed
- Hebrew in the screensaver now uses Frank Ruhl Libre — a traditional, scriptural Hebrew face — in the rain and on the "צור קשר" calls-to-action.
- The matrix is now a single green (dropped the amber Hebrew highlight), and its alphabet now includes the same ASCII the 3D/shape scenes shade with, so the rain and the shapes read as one.
- Between-scene transitions now sweep the full screen — the rain fills top to bottom before draining out, instead of cutting off mid-wipe.

## v1.28 — 2026-06-12

### Changed
- The matrix rain is now a dense, full curtain — every column a falling stream with a bright head and a fading trail — and never thins to a few stray drops. Hebrew letters now stream through it alongside the katakana.
- Removed π from the rain entirely (and dropped the standalone π-digits scene).
- The "צור קשר" call-to-action now appears on the Voyager and audio-waveform scenes.
- Fixed the Menorah's centering — it was rendering low and clipped; it now sits centred in the frame.

### Removed
- The "transmit" rotating-words scene.

## v1.27 — 2026-06-12

### Changed
- The Menorah is now grown out of the matrix itself — its glyphs condense from the falling rain and lock into shape in a downward sweep, then unravel back into the rain, instead of fading in as an image.
- Reshaped the 3D cochlea into a flatter, snail-like coil — a winding shell with an open aperture, less like an upright horn.
- Restored the original ASCII portrait — the earlier, softer tone-mapped renderings — replacing the edge-detected sketch version.

## v1.26 — 2026-06-12

### Added
- A 3D cochlea — a logarithmic spiral shell winding inward, rendered like the torus.

### Changed
- The Menorah is now green and coalesces in and out through the matrix.
- The solar system's orbital plane tilts over time — a shifting perspective.
- Voyager broadcasts light transmission signals from its dish.
- The portrait is rendered with edge detection — a cleaner, sketch-like face.
- "Coming soon" teasers appear far less often, and removed the Möbius strip.

## v1.25 — 2026-06-12

### Added
- The Knesset Menorah — rendered in gold from hand-supplied ASCII art, coalescing out of the matrix.

### Changed
- Recreated the ASCII portrait — posterized and higher-contrast, so the face reads cleanly instead of as noise.
- The butterfly curve is denser, so its wings fill in.

## v1.24 — 2026-06-12

### Added
- More torus-style 3D surfaces — a sphere, a Möbius strip, a coil spring, and a twisted torus, all rendered like the spinning donut.

### Changed
- The "brain" window's second pane now streams varied network commands (ss, dig, ping, traceroute, arp, nmap, curl, whois) instead of the reasoning log; network commands moved out of the focus pane, which now stays on SOC work.
- The encryption scene now runs in reverse — a big salted cipher block decrypts to reveal one line: the slogan.
- The geometry shapes (golden spiral and the rest) now rotate continuously, so they never freeze mid-scene.
- Removed the contact line from the terminal (it lives on the molecule and in the rotating-words scene) and dropped the oscilloscope scene (kept the audio waveform).

## v1.23 — 2026-06-12

### Added
- A rotating-words scene — the slogan, the contact line, LinkedIn and "coming soon" teasers scramble in like the site title.
- Real SOC operations in the terminal — SIEM detection of hostile sources, alert triage (MITRE technique + IOC enrichment), and threat hunting.

### Changed
- The molecule is now true 3D — rotating, with depth-shaded atoms and bonds.
- The 3D solids (cube, tetrahedron, pyramid) read clearly as 3D now — ambient light plus a depth gradient across each face — and are zoomed in; the pyramid uses precise Giza proportions and sweeps from a top-down to a side view.
- The portrait now uses the brighter artwork with its background removed.
- Shortened the matrix wipe between scenes.
- Added a copyright notice (code and footer).
- Removed the RF scene.

## v1.22 — 2026-06-11

### Added
- An audio-waveform oscilloscope — just the signal, filled from the centre line.

### Changed
- Removed the RF scene and the GRC·LABS brand screen.

## v1.21 — 2026-06-11

### Added
- Three new ASCII scenes — an analog oscilloscope with a live sweeping trace, an AES encryption illustration (plaintext turning to ciphertext round by round), and a 3D tribute to Voyager.
- More terminal commands — netstat, nslookup, mpremote and an SMTP session — alongside the existing ones.

### Changed
- The pyramid is now a single 3D solid that turns to show top-down and side views; dropped the flat pyramid scenes and the π scene.
- The GRC·LABS illustration now uses the site's display font.
- Higher ASCII resolution for the 3D shapes.
- The contact line is now a short "צור קשר", left-aligned at the top of the terminal.
- Replaced the circuit-board scene with the oscilloscope.

## v1.20 — 2026-06-11

### Added
- A 3D cube and a tetrahedron with a hollow sphere at its centre — rendered like the torus.

### Changed
- The matrix rain now uses a richer charset (katakana, kanji, Greek and symbols, with the digits of π streaming through) and coalesces in and out more smoothly.
- The contact line now sits at the top of the terminal session, in green.
- RF is now a conversation between components — packets hop node to node with wave rings at the sender.
- Every molecule scene now carries the contact line.
- Dropped the Menorah and removed the sun over the pyramids.

## v1.19 — 2026-06-11

### Changed
- The Menorah now has straight, angular branches (Knesset style) instead of curved ones.

## v1.18 — 2026-06-11

### Added
- A π scene — the digits of π spiral outward as if being computed, place by place.
- A 3D RF link — spherical wavefronts broadcasting from an antenna.

### Changed
- GRC·LABS now coalesces out of the matrix rain and dissolves back, instead of the flat ASCII-art.
- The Menorah is now unlit and coalesces out of the matrix and back, in its classic seven-branched shape.
- The portrait now shows only for a moment as the matrix forms and clears.

## v1.17 — 2026-06-11

### Added
- More terminal scripts in the focus pane — alongside `pip install`, an SSH login to the workspace, a `ping google.com` reachability check, and an interactive Python session running the risk model — each themed to the chosen service.
- Four new ASCII scenes — a drawn Giza scene sampled into ASCII, the seven-branched Temple Menorah in gold with flickering flames, a printed-circuit board with chips and travelling signal pulses, and an orbital astronomy simulation.

## v1.16 — 2026-06-11

### Added
- GRC·LABS rendered as live ASCII art — a decrypt reveal that keeps shimmering.

### Changed
- The "brain" window varies again — one, two or three panes — and its reasoning pane now keeps working: a looping analysis log that ticks each pass off with "done · OK" instead of going idle.
- The ASCII portrait now coalesces out of the matrix rain and dissolves back into it — no longer static.

## v1.15 — 2026-06-11

### Changed
- The 3D pyramid now holds a steady three-quarter angle (slow spin) so its faces read clearly, with ASCII shading varying across each face.
- Dropped the framed message banner — the matrix rain carries the message moments now.

## v1.14 — 2026-06-11

### Fixed
- The ASCII portrait now crops tight on the face so it fills the frame, centred — no longer small, low or clipped.

## v1.13 — 2026-06-11

### Added
- A real 3D rotating pyramid — z-buffered and face-shaded, spinning like the torus.

### Changed
- The "brain" window now always splits into three panes — a focus stream, a reasoning log, and a live 3D render — with different content each time.
- The matrix rain now honours π — each column streams the digits of π, and the π glyph itself surfaces in amber.
- The ASCII portrait now fits the frame cleanly (no longer clipped) and cycles through a few renderings.
- Replaced the "Tailored Information Security" message with the GRC·LABS mark.

## v1.12 — 2026-06-11

### Added
- A live "thinking" indicator in the status bar — a spinner and rotating Hebrew status words (בטיפול / בבדיקה / התנעה) — so the session never reads as idle.

### Changed
- Removed the static holds — the geometry shimmers, the pyramids catch a slow light sweep, and the brain window more often runs a live 3D render.

## v1.11 — 2026-06-11

### Changed
- The screensaver's "brain" window now varies its layout — sometimes a single focus pane, sometimes focus plus a reasoning log, sometimes a three-pane split that adds a live 3D render — so it never reads the same twice.
- ASCII scenes now lay down a faint dot field in the empty cells, giving the space form.
- Restored the previous ASCII portrait rendering — it read better.

### Fixed
- Removed the "install app" (PWA) prompt — the site stays a plain page, nothing to install.

## v1.10 — 2026-06-11

### Changed
- Window transitions are back to the matrix-rain wipe — it fills, then drains down and out to reveal the next window, replacing the sideways slide.
- The "brain" window's right pane now reads as a live CLI reasoning log — prompt, spinner, a tree of checks and a status column — instead of a drawn thought-tree.
- Gave the Giza pyramids real depth — a sunlit face and a shadowed face meeting at a bright ridge, with shadows cast on the sand.
- Opened up the water molecule's bond angle.
- Changed a screensaver message line to "Name your challenge".

### Fixed
- The ASCII portrait now reads clearly — reworked tone mapping — and the subject window surfaces a little more often.

## v1.9 — 2026-06-11

### Changed
- Rebuilt the screensaver as one continuous tmux-style session — a persistent status bar, windows that switch with a slide, and no full-screen swaps; everything now flows inside the CLI.
- Updated the title on the subject card to CEO.

### Added
- A "brain" window — a focused `pip install` stream on the left and a lateral thought-tree on the right that fans each service's sub-topics out, so the work reads as thinking broad and deep at once.
- More ASCII animations — a rotating torus, an oscilloscope-style lissajous curve and Conway's Game of Life; the golden spiral now bleeds full-screen.
- Hebrew message windows — the slogan and short calls-to-action decrypt inside a self-drawing frame.
- The digit streams — in the rain and the message scramble — are now the decimals of π and e, not random noise.
- Planted a handful of short Hebrew lines that surface briefly and sparsely inside the ASCII — an Easter egg, found rather than shown.
- Added more ASCII figures to the rotation — the Sierpiński gasket, the Lorenz attractor, a butterfly curve, golden-angle phyllotaxis, base molecules (water, CO₂, methane, ammonia, salt) and the Giza pyramids.

## v1.8 — 2026-06-11

### Changed
- Softened the screensaver's pacing — gentler typing, longer holds, and clearer separation between the `pip install`, `ssh-keygen` and response blocks.
- Reworked the matrix transition between scenes — it now fills the screen, flows all the way to the bottom and drains out before the next scene fades up, instead of cutting off mid-animation.
- Dropped the breathing zoom from the geometry and portrait scenes — calmer, less busy.
- Spaced the GET commands further apart — one service per cycle, then two other scenes before the next GET.

## v1.7 — 2026-06-11

### Changed
- Reworked the screensaver's GET scenes into a bash/pip flow — `pip install` resolves and installs dependencies, a faked `ssh-keygen` produces a fingerprint and a dense randomart signature, then the service response.
- Geometry scenes are now square ASCII-art grids — golden spiral, sine waves, DNA helix; dropped the sunflower and tree shapes.
- The matrix wipe between scenes now sweeps the full screen over about three seconds.

## v1.6 — 2026-06-10

### Changed
- Rebuilt the screensaver as a single scene console — matrix rain now only opens and wipes between scenes (no curtain), everything else plays inside one terminal, and the glitch/scanline effects are gone. Calmer and more fluid.
- GET scenes now run a winget-style install, a readable typed response with a CLI "processing" beat, an output that opens with an SSH-randomart signature, and the Hebrew call-to-action inline in the terminal.
- Added large ASCII geometry scenes — golden spiral, sunflower phyllotaxis, sine waves, fractal tree, DNA helix — plus an occasional breathing ASCII portrait.

## v1.5 — 2026-06-10

### Changed
- Softened the screensaver's coalescing text — the GRC·LABS wordmark and capability/credential names now emerge and melt back into the rain as a ghosted glow, not hard text.
- Reinstated the ASCII-portrait mode (intermittent) with stronger contrast so the face reads clearly in green, plus a brief decrypt reveal.
- Added subtle CRT effects — scanlines, a slow sweep, and an occasional glitch.

## v1.4 — 2026-06-10

### Changed
- Refined the Privacy & DPO wording — aligned with national privacy-authority requirements.
- Rebalanced the hero — a smaller, supporting portrait so the wordmark and value proposition lead.
- Reworked the screensaver — the demo terminal is now a raw full-screen console that runs winget-style GET installs, each streaming a full service response (a different command every cycle). Matrix rain still resolves into GRC·LABS; triggers after 9s idle.
- Set the site to English-only for now — hid the Hebrew toggle (Hebrew content and RTL support remain in the code, ready to switch back on).

## v1.3 — 2026-06-10

### Changed
- Screensaver enhancements — a wider, centered terminal window, richer Matrix rain that resolves into more lines (capabilities and credentials), expanded GET sequences, and stylized demo-only shell commands.
- Aligned the certification badges directly beneath the portrait, and gave the contact section a stronger, framed treatment.
- Sharpened the challenge section copy and refined the Hebrew hero line.

## v1.2 — 2026-06-09

### Added
- Favicon and full icon set — the green pulse-dot mark.
- Cyber screensaver — Matrix rain that resolves into the slogan, and a typed GET-command terminal. Appears after 30s idle; any key, click or scroll dismisses it. Honors reduced-motion.
- This public version-history page.

### Changed
- Sharpened the Hebrew copy — a stronger credentials heading and a pass of native-Hebrew fixes.

## v1.1 — 2026-06-09

### Internal
- Rebuilt the single-file site into a structured static project — separate styles, scripts and image assets. No visible change.

## v1.0 — 2025-03-16

- Public launch — Tailored Information Security. The GRC·LABS practice goes live.
