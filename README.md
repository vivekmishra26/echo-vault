<h1 align="center">ECHO VAULT</h1>
<p align="center"><strong>Break the loop. Steal the impossible. Bring Nyx home.</strong></p>

<p align="center">
  <a href="https://echo-vault.woodypiano129.chatgpt.site/"><img src="docs/play-now.svg" width="304" alt="PLAY NOW — ECHO VAULT on ChatGPT Sites"></a>
</p>

<p align="center">
  <a href="https://github.com/vivekmishra26/echo-vault/archive/refs/heads/main.zip"><strong>Download the game ↓</strong></a>
  &nbsp; · &nbsp; <a href="#your-first-heist">How to play</a>
  &nbsp; · &nbsp; <a href="#controls">Controls</a>
  &nbsp; · &nbsp; <a href="#the-campaign">Campaign</a>
</p>

![Echo Vault title screen with a hooded thief overlooking a neon skyline and a message from Nyx](docs/screenshots/skyline.png)

> **NYX**　…Hey. You still on this frequency? It’s Nyx. I think I’m stuck in here.
>
> **YOU**　Nyx? I’ve been looking for you for seven years.
>
> **NYX**　Seven years? You were right beside me a minute ago.

You’re a thief with a radio, a few seconds on the clock, and a vault full of doors that take more than one person to open. Every time you rewind, an **Echo** repeats your last run. By the third loop, you can be in three places at once.

## Play offline

1. [Download the ZIP](https://github.com/vivekmishra26/echo-vault/archive/refs/heads/main.zip) and extract it.
2. Open **[index.html](index.html)** from the extracted folder in your browser.
3. Choose **Listen** to hear Nyx’s first call, **How to Play** for a guided demo, or **Initiate Heist** to jump straight in.

The entire game lives in `index.html`, including both voices. You can copy that file to another device and leave the rest behind. No install, build step, or internet connection required.

## Play online

[Play ECHO VAULT on ChatGPT Sites](https://echo-vault.woodypiano129.chatgpt.site/) · [GitHub Pages mirror](https://vivekmishra26.github.io/echo-vault/) · [Netlify mirror](https://scintillating-centaur-edca6b.netlify.app/)

## Your first heist

1. **Stand on the amber plate.** You’re the cyan diamond. When the wire turns green, the gate opens.
2. **Rewind while standing still.** Press **Space** or tap **Loop**. Your violet Echo will retrace your route and stay where you stopped.
3. **Head for the exit.** Give your Echo time to reach the plate, then slip through the gate and into the green hexagon.

![Dual Lock with two numbered violet Echoes holding plates while the cyan thief approaches the exit](docs/screenshots/dual-lock.png)

*Room 02 · Dual Lock — Both plates need a body. Your past selves have it covered.*

The clock also rewinds you when it runs out. A camera or an active pulse laser restarts your current attempt **without** saving it. Your earlier Echoes survive, so you can try a different route.

## Controls

| Action | Keyboard | Mouse or touch |
| --- | --- | --- |
| Move | **WASD** or **Arrow keys** | Drag on the vault or use the thumbstick |
| Record an Echo and rewind | **Space** | Loop |
| Remove the newest Echo | **Z** | Undo |
| Restart the room and clear its Echoes | **R** | Reset |
| Toggle sound | **M** | Mute / Unmute |
| Advance after a breach | **Enter** or **Space** | Next room button |
| Return to the title screen | **Esc** | Menu |

![Landscape phone layout with the thumbstick on the left and Loop, Undo, Reset, Mute and Menu on the right](docs/screenshots/landscape.png)

*Room 05 · The Grand Vault — Turn your phone sideways to steer with your left thumb and rewind with your right.*

## The campaign

| Rooms | Chapter | What changes |
| --- | --- | --- |
| 01–10 | **The Perimeter** | Park Echoes on pressure plates, chain gates, and steal your first Data Key. |
| 11–20 | **Panopticon** | Hold blue jammer plates to cut camera feeds before crossing their sightlines. |
| 21–30 | **Phase Shift** | Send Echoes through paired portals to reach sealed rooms. |
| 31–40 | **Chrono Lock** | Latch gold nodes for the current loop and cross pulse lasers while they’re dark. |
| 41–50 | **The Singularity** | Coordinate the whole crew across multiple rooms and find out what happened to Nyx. |

**Going for all 150 stars?** Finish each room at or below its Echo par for three stars. Clear every room in a chapter to unlock a new motion trail. Open the **Signal Log** to equip it, replay conversations, or try a different reply.

Progress is saved in your browser on the current device. **Reset** restarts one room. **Reset Progress** on the home screen clears the campaign save. To explore any room without clearing the previous ones, switch **Locked** to **All Open**.

## Under the hood

The vault runs on HTML5 Canvas and vanilla JavaScript. Physics and recordings share a fixed 60 Hz clock, so an Echo hits its marks at the same point in each loop. The skyline is drawn in code, Web Audio synthesizes the effects, and 182 embedded voice clips give Nyx and the thief their dialogue.

The images in `docs/screenshots/` are only used by this README.

---

<p align="center">Created by <a href="https://github.com/vivekmishra26">Vivek Mishra</a></p>
