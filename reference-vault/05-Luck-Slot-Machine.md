# Luck slot machine (replaces the reference's three dice)

Each **sugar type** has its own luck machine.
- Basic sugar: 2 reels. Better sugar: 3 reels, then more.
- Better sugar also widens **what the reels can roll**: from plain luck multipliers up to symbols that boost mutation chance, size chance, or rarity.
- Server rolls the result first; the client only animates the reels to it.
- Reel symbols, weights and reel counts per sugar all live in the balance config.
- Result text gets flashier as it grows (green → rainbow), like the reference's x1 → x120.
