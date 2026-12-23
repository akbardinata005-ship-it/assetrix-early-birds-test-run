# How Assetrix redemption stays neutral

#AssetrixEarlyBirds

A common question about bonding-curve tokens: when someone redeems, who pays? In many designs the answer is "everyone else", because the redeemer drains collateral and leaves a thinner backing for the remaining holders. Assetrix is built to avoid that transfer.

The mechanism, as I verified it on Arbitrum Sepolia: a holder position is a claim on a share of the collateral pool, not a pile of tokens with a price tag. When I deposited 1,000 tUSDC, the position minted 19,523.99 ASTRX and withheld 277.46 as the issuance fee. The core reported a backing of about $0.00628 per token and a mint price of about $0.05045 at that moment — two different numbers, because the mint price sits on the curve above the backing.

Redemption works in the opposite direction at the backing level. I split the position into two equal parts and redeemed one: 492.57 tUSDC came back, the full collateral share of that half, with no fee withheld. The other half, when closed into tokens instead, issued 9,761.996 ASTRX with 0 withheld.

Why this is neutral: the redeemer takes out exactly the collateral their share represents, so the backing per remaining token does not move because of their exit. Nobody subsidises the exit, and the exit does not subsidise anybody. The issuance fee on the way in is the protocol's revenue; the way out is clean.

That asymmetry — fee on entry, none on exit, redemption at backing — is the whole design in one sentence. It means holding is a bet on the curve and the collateral, not a race to leave before others do.

This is a participant's explanation for the Early Birds programme, based on my own test run (https://github.com/akbardinata005-ship-it/assetrix-early-birds-test-run). Not financial advice. Official site: assetrix.org. #AssetrixEarlyBirds
