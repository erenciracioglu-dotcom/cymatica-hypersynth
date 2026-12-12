# CYMATICA × HyperSynth

A mashup of two browser instruments, [CYMATICA](https://github.com/erenciracioglu-dotcom/cymatica) and [HyperSynth 4D](https://github.com/erenciracioglu-dotcom/hypersynth-4d). You build a song in CYMATICA, then step into 3D Cinema and play HyperSynth's worlds over it.

**Open it: https://erenciracioglu-dotcom.github.io/cymatica-hypersynth/**

![HyperSynth's Fractal Cathedral playing over a CYMATICA song](docs/screenshot.jpg)

## How it works

1. **Make a song in CYMATICA.** Nothing changed here: place crystals around glowing instrument "hearts". Distance from the heart is time, height is pitch, and glowing sand draws the harmony.
2. **Press the red Cinema button** (or `C`). On phones and tablets the button sits in the bottom-left corner. Cinema opens in HyperSynth's Fractal Cathedral, on Fractal flight.
3. **Play over your song.** Click and drag on the screen, or use the pads and keys (`Q`–`F`, `Z`–`/`). Every note follows your song's key, scale and tempo, including 53-comma makam steps, so nothing clashes.
4. **Switch views** from the bar at the top. CYMATICA's own cameras are on `1`–`4` (Topography, Horizon, Relief, Kaleidoscope) and HyperSynth's worlds are on `5`–`8` (Cathedral, Mercury, Tunnel, Aurora). `Esc` leaves Cinema.

![The four HyperSynth worlds](docs/worlds.jpg)

- **Your song is the backing track.** `Space` pauses and plays it. You can also pick one of HyperSynth's own backing tracks, such as Neon Rave 2099. The song then pauses, and continues from the same beat when you go back to it.
- **Loop recording** lays down two-bar layers on your song's sixteenth-note grid.
- **One sound, one recording.** HyperSynth plays through CYMATICA's audio engine. The video recorder (`V`) captures whichever world is on screen, with both instruments.
- While a HyperSynth world is up, CYMATICA stops drawing its own 3D view, so the graphics card draws only one world.
- **On phones** the instrument panel folds to a bar above the dock (tap its title to open it), two fingers pinch to zoom and pan, and Cosmos → Sand density → **Off** turns the sand grains off for slow phones.

![CYMATICA with the Cinema button](docs/editor.jpg)

One HTML file, no server, works offline. Download `index.html` and open it in Chrome or Edge. Built with Claude.

---

## Türkçe

İki tarayıcı enstrümanının birleşimi: [CYMATICA](https://github.com/erenciracioglu-dotcom/cymatica) ve [HyperSynth 4D](https://github.com/erenciracioglu-dotcom/hypersynth-4d). Şarkını CYMATICA'da kurarsın, sonra 3B Sinema'ya geçip HyperSynth'in dünyalarını o şarkının üstüne çalarsın.

- Kırmızı **Cinema** düğmesi (ya da `C`) Fraktal Katedral'i Fractal flight ile açar. Telefonda ve tablette düğme sol alt köşededir.
- Ekrana tıklayıp sürükleyerek, pedler ve tuşlarla çalarsın. Notalar şarkının kök notasını, gamını ve temposunu izler; makamlarda 53 koma mikrotonları da dahil.
- `1`–`4` CYMATICA'nın kameraları, `5`–`8` HyperSynth'in dünyaları. `Esc` sinemadan çıkar.
- Arka planda senin şarkın çalar; `Boşluk` durdurup başlatır. HyperSynth'in kendi eşliklerinden birini seçince şarkı durur, geri dönünce aynı vuruştan devam eder.
- Telefonda enstrüman paneli alttaki şeridin üstünde katlanır (başlığına dokununca açılır), iki parmakla yakınlaştırıp kaydırabilirsin; Cosmos → Sand density → **Off** kum parçacıklarını tamamen kapatır.
- Döngü kaydı şarkının ızgarasına oturur. Video kaydı (`V`) ekrandaki dünyayı ve iki enstrümanın sesini birlikte kaydeder.

Tek HTML dosyası; sunucu ya da internet gerekmez.
