# Mint price vs backing: the two numbers Assetrix keeps apart

#AssetrixEarlyBirds

Every Assetrix holder account shows two prices, and confusing them is the fastest way to misunderstand the protocol. I ran into both during my Arbitrum Sepolia test run, so here is the distinction with real numbers.

When I deposited 1,000 tUSDC, the core reported a backing of about $0.00628 per ASTRX and a mint price of about $0.05045. The backing is the collateral value standing behind each token already issued — the floor that redemption pays out at. The mint price is what a new deposit pays on the bonding curve. It sits above the backing, and the gap is not an error: it is where the issuance fee and the curve premium live.

The deposit confirmed it. My 1,000 tUSDC bought a position of 19,523.99 ASTRX with 277.46 withheld as the fee. At the backing price alone I would have expected far more tokens; at the mint price the maths lines up. Buying happens at the curve, never at the backing.

Redemption is the mirror image. Splitting the position and redeeming one half returned 492.57 tUSDC — the collateral share at backing, in full, no fee. Closing the other half into tokens issued 9,761.996 ASTRX with 0 withheld.

So the rule is simple: in at the mint price, out at the backing. The spread between them is the cost of entry and the protocol's margin, visible before you sign, not discovered after. And neither number is the Uniswap pool price, which is a third thing entirely — a market quote that can sit anywhere relative to the other two.

Keeping the three apart — backing, mint price, market price — turns the holder account from a black box into arithmetic you can check. I checked it, and it added up.

Based on my own test run: https://github.com/akbardinata005-ship-it/assetrix-early-birds-test-run. Not financial advice. Official site: assetrix.org. #AssetrixEarlyBirds
