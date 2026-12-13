# Dice to BIP39 word table (pairs method)

A printable lookup table for turning ordinary six-sided dice rolls into BIP39 seed words, without any device generating the randomness.

![Page 1 of the table](images/page-1.png)

## Files

| File | What it is |
|---|---|
| `DiceRollBIP39_pairs.pdf` | The 4-page printable table (US Letter) |
| `DiceRollBIP39.xlsx` | The spreadsheet the table is generated from, with formulas, so you can check how it was built |
| `images/` | PNG copies of each page |

## How it works

Each word takes 5 dice, read as two pairs and one single die:

1. **Pair 1** (2 dice) picks the block. Read them as a two-digit number, e.g. 3 then 5 is `35`.
2. **Pair 2** (2 dice) picks the row inside that block.
3. **One die** picks the column: odd or even.

If either pair comes up **63, 64, 65 or 66, re-roll that pair**.

## Why it is unbiased

- A pair of dice has 36 outcomes. Throwing away the four outcomes 63–66 leaves 32 equally likely outcomes, which is exactly 5 bits.
- Two pairs give 5 + 5 = 10 bits (1,024 combinations), and the odd/even die adds 1 bit, so each word is 11 bits: 2^11 = 2,048, the size of the BIP39 list.
- Every word is equally likely. Re-rolling instead of "wrapping around" is what keeps it that way; any scheme that maps 36 outcomes onto 32 without re-rolling makes some words more likely than others.
- On average a pair needs 36/32 ≈ 1.13 throws, so a word takes about 5.5 dice.

The word for a roll is word number `(block × 32 + row) × 2 + column` (counting from 0) in the official BIP39 English list, where block and row are the position of the pair in the list 11, 12, … 16, 21, … 56, 61, 62 and column is 0 for odd, 1 for even.

## Verifying the table

Don't trust the PDF; check it. The table was checked against the [official BIP39 English wordlist](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt): all 2,048 words appear exactly once, and they fall in the positions given by the formula above. You can repeat the check with the spreadsheet or a few lines of code.

## The last word is a checksum

A BIP39 phrase includes a checksum in its last word:

- **12 words:** roll 11 words, plus 7 more bits for the 12th word. The remaining 4 bits are the checksum.
- **24 words:** roll 23 words, plus 3 more bits for the 24th word. The remaining 8 bits are the checksum.

Use an offline, air-gapped tool or your hardware wallet's "enter my own words" option to finish the last word. Many hardware wallets will list the valid final words for you.

## Safety

- Roll and write offline. Never type your words into a website or an online computer.
- Use real dice and roll them properly; don't "choose" numbers.
- Write the roll down before looking up the word, and double-check each lookup.
- Use at your own risk.
