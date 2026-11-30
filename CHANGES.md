# Aurora Cine House – Stitch v6 (on top of v5)

3D hall
- Screen rebuilt as one smooth 96-segment arc with a uniform thin bezel (top, bottom and both sides share the same curve) on every screen.
- No black wait: pressing View Seat in 3D shows the hall at once, the entrance door starts opening after a fraction of a second and you walk in.
- RGB is now on the stairs only (each step edge). The RGB button switches it to plain warm step lights. No RGB on walls or ceiling.
- Whole hall is darker / less bright with house lights on (ambient, hemisphere and wall lights lowered).
- Stage rail darkened (it was a bright band in some views).
- Left/right: the 3D hall follows the seat map exactly as printed (page-left = left when you face the screen). If your map should be read the
  other way round, set  AUR_MIRROR = true  in the "aurora-core" script block and the hall flips.
- Real video on the 3D screen: put an mp4 (same site / CORS-enabled) in AUR_VIDEOS and the curved screen plays it. YouTube cannot be drawn onto a
  3D surface (browsers block it), so YouTube plays on the Home hero and the full-screen player instead.

Screen 3 (new): medium 4DX auditorium
- screen3.html: 8 rows (A-H) x 12 seats = 96 seats, own seat map, entrance + exit, 4DX price (Rs 249.9 / seat) and reservation panel that updates.
- 3D: same hall engine, 4DX motion (seats and camera rock gently while the show plays).
- Home: the Screen 3 showtimes now read "4DX Motion - Screen 3" and open this page.

Home
- Offers appear in the middle of each trailer slot (glass card, rotates through three offers).
- "ADD TRAILER LINKS" button: paste a YouTube link per movie (and optionally a new title). The hero plays that trailer, the full-screen player
  uses it, and the movie poster is taken from the trailer thumbnail. Saved in the browser (localStorage).
- I did not pre-fill trailer IDs: searching returned a mix of official, fan-made and AI-made uploads and I could not confirm an official one.


## Responsive, booking and screen media update
- Removed page-level browser zoom and added responsive layouts for small phones, tablets and desktop widths.
- Made Movies, About and Offers navigation available on mobile and linked to working homepage sections.
- Added dedicated About and Offers sections on the homepage.
- Synchronized all auditorium pages with the homepage's Kalki 2898 AD, Jawan and RRR metadata, posters and official trailer IDs.
- Saved the selected movie when a user chooses an auditorium, then used that selection in the 3D hall instead of defaulting to Kalki.
- Fixed the Screen 1 seat tooltip so it measures and clamps itself inside the seat-map container, including edge seats.
- Increased curved screen tessellation and aligned the screen and bezel to the same center to reduce visible seams.
- Added a 3D screen-media player with official film trailers and real campaign videos from Coca-Cola India and Samsung India. YouTube is rendered in a browser overlay because its cross-origin player cannot be used as a direct WebGL video texture.
- Added safe-area-aware mobile HUD, player and modal layouts. Source checks completed; physical-device visual testing remains necessary.
