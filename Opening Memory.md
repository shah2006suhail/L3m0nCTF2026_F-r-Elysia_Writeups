# Opening Memory  — Writeup

**Level/Domain:** Low / Steg  

## Challenge

The challenge involves analyzing a gif file that shows the opening heart locket gif meme which has a picture of Elysia and says Elysia my Beloved,

## Solve Path

	1. Extract the ZIP archive appended after `Opening_Memory.gif`'s `0x3B` EOF byte to obtain `Lunar_Vow_Crimson_Love.png`.
	2. Read the null-terminated Red-channel LSB string (`Vhfrqg_Iodph-Fkdvhu`) from `Lunar_Vow_Crimson_Love.png`.
	3. Reverse the `+3` Caesar shift (hinted by *Lunar Vow: Crimson Love* and her Caesar stigmata theme) to recover `Second_Flame-Chaser`.
	4. Read the GIF89a comment metadata (`Algorithm: RC4 (Base64) | Data: PyX2+7GN5wr45Bk2EX4GQjCaQHqYyIshOOUSHQh9Cw==`) and RC4-decrypt the Base64 payload using `Second_Flame-Chaser` to get `L3m0n{3lysi4_My_TruE_H3rrsch3r}`.

## Flag

`L3m0n{3lysi4_My_TruE_H3rrsch3r}`