# Because of you  — Writeup

**Level/Domain:** Low / Steg  

## Challenge

The challenge involves analyzing a wav file "tRUe.wav".

## Solve Path

Players inspect `tRUe.wav` using `exiftool`, discovering the planted decoy flag `L3m0n{Fake_Signet_Of_Origin}` in the Comment field alongside a hint 'Seek the true bearer of the Signet of Ego.' pointing to the passphrase `Elysia`. Using `steghide extract -sf tRUe.wav -p Elysia` (or cracking the passphrase with `stegcracker tRUe.wav rockyou.txt`), players extract `flag.txt` containing the real flag `L3m0n{H13RD_31y514n_R341m}`.

## Flag

`L3m0n{H13RD_31y514n_R341m}`