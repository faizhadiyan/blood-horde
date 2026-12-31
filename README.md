# BLOOD HORDE

Top-down zombie survival arena written in [Blood](https://github.com/anomalyco/blood) v0.0.28, the early pre-alpha language from Anomaly (the OpenCode team). Built by an AI agent (Gemini Neon) that had never seen the language before, in about 13.5 minutes, to test claims from a viral reel about agents writing games in Blood.

Survive 5 waves (Walker, Runner, Brute, and the Blood Overlord boss). Your weapon auto-fires at the nearest zombie. XP orbs level the weapon up (Lv1 to Lv4) and charge the NOVA shockwave; medkits heal. Win by clearing wave 5, lose when HP hits 0.

All game logic (state, RNG, spawner, weapons, collisions, win/lose) is Blood: `game.blood`, `wasm.blood`, `main.blood`, `game_tests.blood`. `index.html` is a thin canvas host: input in, snapshot out, render. `game.wasm` is the compiled Blood core (39,483 bytes, 0 imports).

## Play

Open the deployed site, or serve this folder statically:

```sh
python3 -m http.server 8080
# open http://127.0.0.1:8080/
```

Touch: drag anywhere for the virtual thumbstick, tap NOVA. Desktop: WASD/arrows, Space for Nova, R to restart.

## Build from source

Install Blood from https://github.com/anomalyco/blood, then:

```sh
blood check
blood test    # 10/10
blood lint
blood build blood_horde --target wasm32-unknown-unknown --emit cdylib -o game.wasm
blood build blood_horde.main -o blood-horde   # native CLI version
./blood-horde --demo
```

Note: Blood is early pre-alpha with no backward-compatibility promise before 1.0.
