# Moola Market
 
Moola has ceased operations and is no longer supported. If you still have tokens deposited, the instructions below explain how to access the contracts directly.
 
## Before you start
 
- You need the wallet that holds your Moola deposit (mTokens), connected to Celoscan through a browser wallet such as MetaMask, on the Celo network (chain ID 42220).
- You need a small amount of CELO in that wallet to pay transaction fees.
- Only use the contract addresses in this document. Moola will never contact you with a link or ask for your seed phrase.
- Amounts are entered in raw units: 18 decimals. 1 token = `1000000000000000000`.
 
## Contract addresses
 
| Contract | Address |
|---|---|
| Moola v2 Lending Pool (proxy) | `0x970b12522ca9b4054807a2c5b736149a5be6f670` |
 
| Asset | Underlying token address (use this as `asset`) |
|---|---|
| CELO | `0x471EcE3750Da237f93B8E339c536989b8978a438` |
| USDm (formerly cUSD) | `0x765DE816845861e75A25fCA122bb6898B8B1282a` |
| EURm (formerly cEUR) | `0xD8763CBa276a3738E6DE85b4b3bF5FDed6D6cA73` |
| BRLm (formerly cREAL) | `0xe8537a3d056DA446677B9E9d6c5dB704EaAb4787` |
| MOO | `0x17700282592D6917F6A73D0bF8AcCf4D578c131e` |
 
## Withdraw your deposit
 
1. Open https://celoscan.io/address/0x970b12522ca9b4054807a2c5b736149a5be6f670#writeProxyContract
2. Click **Connect to Web3** and connect your wallet.
3. Open **withdraw** and enter:
 
| Field | Value |
|---|---|
| asset | The underlying token address from the table above (for an mcUSD deposit, use the USDm address) |
| amount | `115792089237316195423570985008687907853269984665640564039457584007913129639935` to withdraw everything, or a raw amount |
| to | Your own wallet address |
 
4. Click **Write** and confirm in your wallet.
5. Repeat for each asset you deposited.
 
The underlying tokens arrive in your wallet and your mTokens are burned. Check the result on your address's **Token Transfers** tab on Celoscan.
 
## If withdraw fails because you still owe a small amount
 
If you borrowed from Moola, a small remaining debt can block your withdrawal (error `6`). Repay it first, then withdraw.
 
### 1. Estimate the amount you owe
 
1. Open your address on Celoscan (https://celoscan.io/address/YOUR_ADDRESS) and open the **Token Holdings** dropdown.
2. Look for a Moola debt token, named along the lines of "Moola variable debt" plus the asset you borrowed. Its balance is roughly what you owe. It does not include interest added since your last transaction, so the actual debt is slightly higher.
 
[ASSUMPTION: the debt tokens appear in Token Holdings and their names identify the asset. Not yet checked on a live account.]
 
You do not need the exact figure. The repay step below pays off exactly what you owe, as long as your approval and wallet balance cover it.
 
### 2. Approve the pool to take the repayment
 
1. Open the page of the token you borrowed (for example https://celoscan.io/address/0x765DE816845861e75A25fCA122bb6898B8B1282a#writeProxyContract for USDm; if the token has no Write as Proxy tab, use Write Contract).
2. Connect your wallet and open **approve**:
 
| Field | Value |
|---|---|
| spender | `0x970b12522ca9b4054807a2c5b736149a5be6f670` |
| amount | Your estimate from step 1 plus 5%, in raw units. If you are unsure, enter your full wallet balance of that token. |
 
3. Click **Write**, confirm, and wait for it to confirm on chain. Your wallet needs to hold at least the amount you owe.
 
### 3. Repay
 
1. Go back to https://celoscan.io/address/0x970b12522ca9b4054807a2c5b736149a5be6f670#writeProxyContract and open **repay**:
 
| Field | Value |
|---|---|
| asset | The address of the token you borrowed |
| amount | `115792089237316195423570985008687907853269984665640564039457584007913129639935` to repay the full debt |
| rateMode | `2` (variable) |
| onBehalfOf | Your own wallet address |
 
2. Click **Write** and confirm. If it fails, your approval or wallet balance is below what you owe: approve or acquire more of the token and try again. If it fails with error `15`, set rateMode to `1` (stable) and try again.
3. Go back to **Withdraw your deposit**. If the withdrawal now succeeds, the debt is cleared.
 
## Deposits held in Ubeswap liquidity pools
 
If your mTokens are in a Ubeswap pool (for example the mcUSD/mCEUR pool `0xF94fEA0C87D2b357DC72b743b45A8cB682b0716E`), take them out of the pool first:
 
1. If your LP tokens are staked in a farm, call **exit** on the farm contract's Write Contract tab.
2. On the LP token's Write Contract tab, call **approve** with spender `0xE3D8bd6Aed4F159bc8000a9cD47CffDb95F96121` (Ubeswap router) and your raw LP balance (read it with **balanceOf** on the Read Contract tab).
3. On the router's Write Contract tab, call **removeLiquidity** with the pool's two token addresses, your raw LP balance as `liquidity`, `0` for both minimums, your address as `to`, and `4102444800` as `deadline`.
4. You now hold mTokens. Follow **Withdraw your deposit** above.
 
Never send LP tokens to the pool contract itself, and never call `burn` on it directly.
 
## Error codes
 
| Error | Meaning |
|---|---|
| `4` | The pool does not currently hold enough of that asset. Try a smaller amount or try again later. |
| `5` | The amount is more than your deposit. Use the max value above. |
| `6` | You still have an outstanding debt. Repay it first. |
| `15` | No debt of that rate type. Switch rateMode between `2` and `1`. |
| `64` | The pool is paused. Withdrawals are not possible until it is unpaused. |
 
