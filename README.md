# Assetrix holder account test run on Arbitrum Sepolia

#AssetrixEarlyBirds

I went through the full Early Birds test route on Arbitrum Sepolia (chain ID
421614) with a fresh wallet made only for testing:
`0x086468458b462B811ADAE576D60B0B7CA42d687F`. Nothing on this network has
value; the point was to check whether the holder account behaves the way the
documents say it does. ![Holder account on assetrix.org](holder-account.png)

First I added Arbitrum Sepolia to the wallet (RPC
https://sepolia-rollup.arbitrum.io/rpc, explorer sepolia.arbiscan.io) and took
test ETH for gas from an external faucet. Gas on this network is tiny — the
network quoted about 0.02 gwei while I worked — so one small faucet drip
covers the whole route many times over.

Then I took test stablecoins. The documents say one press hands out 10,000
tUSDC, tUSDT or tDAI, inside one daily allowance shared by every address and
currency. I minted 10,000 tUSDC (https://sepolia.arbiscan.io/tx/0xf0b246a84b5a7a899213c2a6bd7f06d1b586d960014da31ba018f409c51ad71f). Before that I checked the
allowance the faucet itself reports: `remainingToday` read 1,200,000 test
dollars, so the press was nowhere near the daily limit. One detail the guide
does not spell out: the mint is a call on the test token itself, and the
faucet contract only counts the draw against the allowance. Calling the
faucet's `draw` directly reverts, because only a registered token may call
it. That is consistent with the source, but a first-time tester following
contract names alone could trip on it.

Opening a position took the two signatures the guide promises: an approval
(https://sepolia.arbiscan.io/tx/0xba41c91da676185ee785b41b50539f93203bc70f55c4f66c8d67002ae1ccc126), then the deposit (https://sepolia.arbiscan.io/tx/0xa5afade8fda6d53be953ba89110491d4adc4242e10ae66705b413239e6d59e54). I deposited 1,000 tUSDC. At the
time, the core reported a backing of about $0.00628 per token and a mint
price of about $0.05045, so I expected the position to hold roughly twenty
thousand ASTRX before the issuance fee, and the `Minted` event confirmed
19,523.99 tokens in the position with 277.46 withheld as the fee.
Keeping the mint price and the market price apart matters here: the deposit
buys at the curve price, not at whatever the Uniswap pool quotes.

For the three actions I chose redeem, close and send. On the Positions
screen I split the position into two equal parts (https://sepolia.arbiscan.io/tx/0x492188b4e87d3c31e5f2161324269c7004d339de5b7003f05d9ccce9b70ec2ed) and redeemed one
part (https://sepolia.arbiscan.io/tx/0x6bc3929c4efaa239da1c0b1d36137ebeaa1418167ea8123c6e7f0ea40ddfddca); the documents say redemption returns the collateral in
full with no fee, and 492.57 tUSDC came back. I closed the other
part into tokens (https://sepolia.arbiscan.io/tx/0x1b88e8c7d405e230ffd9ec460552bf6f4edccf3e1cb75bd014f345e06fb8728f), which issued 9,761.996 ASTRX to my address
with 0 withheld. Finally I sent a tenth of those tokens to a
second address (https://sepolia.arbiscan.io/tx/0x09e1c248b0dfc8200ded93fa6ce38a7383d9527475b10a5bfbe2391a8cdf664f) to check the Transfer screen; it settled like any
ERC-20 transfer.

What was convenient: every figure the screens show can be read back from the
contracts, the sources verify on Sourcify with an exact match, and the whole
route costs almost nothing in test gas. What was less convenient: tWETH and
tWBTC sit in the currency list but take no deposits yet, which is only clear
once you read that they enter dormant; and the faucet's counting contract is
easy to mistake for the minting contract. Everything else matched the
documents, so this is a route report rather than a mismatch report.

This is a participant's test report for the Early Birds programme, not
financial advice and not a promise about the protocol's future. Official
site: assetrix.org. #AssetrixEarlyBirds
