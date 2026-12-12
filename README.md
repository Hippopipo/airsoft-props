# Airsoft Props

Two Arduino Uno R4 firmware projects for electronic airsoft game props, built with [PlatformIO](https://platformio.org/).

- **`Airsoft capture point/`** — hold-to-capture scoring point for two teams.
- **`Airsoft Bomb/`** — arm/defuse bomb prop with a countdown timer.

Both use a 4x4 matrix keypad for input.

## Required parts (both props)

- Arduino Uno R4 (WiFi variant, per `platformio.ini` — Minima also works)
- 4x4 matrix membrane keypad
- Passive buzzer
- Jumper wires / breadboard or perfboard

Exact pin assignments are defined as named constants at the top of each project's `src/main.cpp` — check/adjust them to match your wiring before flashing.

## Capture point

**Extra parts:** 2 momentary pushbuttons (one red, one yellow), 2 small 5 mm LEDs (red and yellow) with 470 Ω resistors, 16x2 character LCD (parallel-wired, e.g. HD44780).

A domination-style point for two teams, Red and Yellow. A team captures the point by holding its own coloured button for 5 seconds: its LED fades up and the buzzer beeps faster as it gets closer, and letting go early loses the progress. The first capture starts the game clock (default 15 minutes). Every time the point changes hands a long beep sounds, the capturing team scores a point straight away, and then it earns another point every few seconds (default 5, with a soft tick each time) until the other team captures it back. Its LED stays lit while it holds the point. The top line of the LCD shows both scores and the time left (`R42  14:59  Y17`); the bottom line shows who holds the point or who is capturing it. The buzzer gives a double beep at 5 minutes left, a triple beep at 1 minute, and counts down the last 10 seconds.

The game ends when a team reaches the goal score (default 100, which takes well over half a 15-minute game of holding the point) or when the clock runs out, in which case the team with more points wins and equal scores are a draw. The winner's LED stays lit (both LEDs on a draw). Hold `#` for two seconds to clear the result, ready for the next game.

After the game the lettered keys show statistics: `B` time each team held the point, `C` how many times each team captured it, `D` each team's longest unbroken hold, and `A` goes back to the scoreboard.

The game is saved every 10 seconds and at every capture (and whenever it ends or is reset), so after a power cut it picks up where it left off; time without power doesn't count. Saves go to a separate area of the R4's flash as a rolling log, so they don't wear out the memory holding the settings.

Press `*` to open the PIN-gated settings menu (default PIN `1234`) to change the game length, how often points are awarded, or the goal score (`0` turns the goal off so only the clock decides), to start a new game, or to switch language. Each setting screen shows the current value until you start typing, and an out-of-range value beeps so you can try again. The game clock keeps running while the menu is open, and a new game length applies from the next game. The team buttons don't work while the menu is open, so it goes back to the scoreboard by itself after 15 seconds without a key press.

## Bomb

**Extra parts:** a red and a green 5 mm LED with 470 Ω resistors (no buttons), four passive piezo buzzers in parallel instead of one, fed from pin 9 through one 100 Ω resistor, an on/off toggle switch between A0 and GND that has to be on to type arming and disarming codes, 20x4 I2C character LCD (e.g. PCF8574 backpack, address `0x27` or `0x3F`), and optionally an MPU-6050 accelerometer board (GY-521) for the movement alarm, on the same I²C bus as the LCD: SDA to A4 and SCL to A5 (the same signals as the SDA/SCL header), VCC to 5V, GND to GND, and the other pins unconnected.

An attacker types the 6-digit arming code on the keypad (each key clicks, and the digits replace the `******` placeholders) and confirms with `#` to plant the bomb. A wrong code shows "Wrong code!" and locks the keypad for 3 seconds. The green LED stays lit whenever the bomb isn't counting down. While armed, it behaves like the Counter-Strike C4: a short high beep with a red blink, the gap shrinking from one second to a tenth of a second as time runs out, then a continuous tone with the red LED solid for the final second. A block on the bottom row swings from side to side in time with the beeps, and the timer counts down in tenths of a second (`01:29.9`). A defender enters the disarming code before time runs out to stop the clock: everything freezes for three seconds, then the bomb shows it's defused (three quick blinks with a rising chirp, green LED back on). If the timer reaches zero, the bomb "explodes": a garbled low rumble that fades out over ten seconds with the red LED flickering, after which both LEDs stay lit. After either ending, three fast beeps every ten seconds remind players that the round is over, until reset. Set the countdown to 40 seconds to match Counter-Strike's C4 timer.

After a round, hold `#` for two seconds to reset the bomb for the next one; a bar fills along the bottom row while you hold, and a short tap does nothing, so a player can't wipe the result by accident. Press `*` from the disarmed, defused or exploded screen to open the settings menu, protected by a 4-digit admin PIN (default `1234`); a wrong PIN shows "Wrong PIN!" and lets you try again. From there you can change the countdown length, the admin PIN (typed twice to confirm), the arming code (default `111111`), the disarming code (default `222222`), the movement alarm (default off), or the language. The countdown and code screens show the current value until you start typing, and an invalid entry beeps so you can try again. Exiting the menu also resets the prop; the menu also exits by itself after 15 seconds without a key press.

Arming and disarming codes can only be typed while the keypad switch is on. With the switch off, the code line reads "Flip switch for keys", a code key gives only a short low beep, and switching off mid-entry clears the half-typed code. The settings (`*`) and the hold-`#` reset after a round work either way. Without a switch fitted codes stay locked; for bench tests, put a jumper wire from A0 to GND.

The movement alarm makes attackers keep carrying the bomb until they plant it. Set it in the menu as a number of seconds (`0` turns it off). While the bomb is disarmed and lying still, a bar fills along the third row of the screen and the bomb beeps each time it's full, every that many seconds, until someone moves it. Moving it empties the bar. Without an accelerometer connected the alarm stays off, and its settings screen says "No motion sensor!".

## Language

Both props can show their text in English or Finnish. Switch in the settings menu: key `6` on the bomb, key `5` on the capture point (shown on the menu's second line in turn with the other options). The choice is saved and survives power cycles. The Finnish text uses the LCD's built-in ä and ö characters. All text lives in one `STRINGS` table near the top of each `src/main.cpp`; the comment above it explains how to add another language.

## Building / flashing

From either project's folder:

```
pio run              # compile
pio run -t upload    # flash to a connected Uno R4
```
