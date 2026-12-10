# Kickle Cubicle Boss Rush

Boss Rush for Kickle Cubicle (NES), v2.

Press **START** on the title screen to go straight to Boss 1, Koke the chicken, with no password needed. Beat him to fight Piro the clown, then Kapan the turtle, then the Wizard King, back to back. No normal stages, no palace cutscenes in between.

After the Wizard King the normal ending plays, then the game goes into Special Game like the original.

The password screen still works if you want to jump straight to a later boss.

## How to use

1. Get your own clean copy of Kickle Cubicle (USA).nes.
   - SHA256: `41894aefb3a52d3f02175a4b5c364c4f6cea356af7b61b3252cd6cff40211912`
   - Size: 262,160 bytes
2. Apply `Kickle_Cubicle_Boss_Rush_v2.ips` to it with Lunar IPS, Floating IPS, or any IPS patcher.
3. The patched ROM should be SHA256 `b38a6697d1b1b971a83b1abf8a04482bb09ebaaa1a74c189c563b3a8cb30553a`.
4. Put it on your flash cart or emulator, press START, and fight Koke.

Do not start with the debug entry (hold Down on controller 1 from power-on, then Up on controller 2) — it does not chain to the next boss.

## Bosses

1. **Koke** — Chicken — Garden Land — password `gMgP GICG`
2. **Piro** — Clown — Fruit Land — password `XDXI EKBY`
3. **Kapan** — Turtle — Cake Land — password `ELGh hHBh`
4. **Wizard King** — Toy Land, final boss — password `LYSe bFBa`

## Testing

Tested in FCEUX 2.6.5. START loads Koke, and the full chain Koke → Piro → Kapan → Wizard King → ending was verified. Death/retry and game-over CONTINUE reload the same boss.

No boss has been beaten by hand yet in testing — wins in testing were Lua-assisted. If you beat a boss for real, that is the last proof this hack is waiting on.
