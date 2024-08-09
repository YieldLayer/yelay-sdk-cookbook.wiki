This recipe explains how to withdraw assets from a smart vault using the Spool v2 SDK within a Next.js frontend project.
We assume you have already set up your project, created a smart vault via [Spool's native Sepolia dApp](https://sepolia.dev.spool.fi/) and made a deposit into that smart vault (could be done using the deposit recipe).

## Prerequisites

Before diving into the code, ensure you have done the following:

1. Cloned this repository and installed the dependencies.
2. Configured the Spool SDK using Sepolia contract addresses and .env file with the necessary environment variables.
3. Created the smart vault and noted its address.
4. Made a deposit into that smart vault.

## Step-by-Step Guide

### 1. Creating the Withdraw Component

#### 1.1. Partial Withdrawal

To withdraw assets from a smart vault, create a component named `WithdrawInput.tsx` in the `components` directory.
Add the input field for the withdrawal amount, a switch to choose between normal and fast withdrawal, and buttons to trigger the withdrawal process.
Call the `handleWithdraw` function on button click to withdraw the specified amount of assets from the smart vault.
The `redeem` function accepts redeem bag struct and the recipient address as arguments.
Redeem bag is a struct, which can be obtained by calling the `getMinimumBurnRedeemBag` function from the `userInfo` view with the user address, vault address, and assets to withdraw as arguments. It calculates the smallest subset of dNFTs to burn to withdraw the specified amount of assets.

```tsx
// components/WithdrawInput.tsx
const handleWithdraw = async () => {
    console.log(`Regular withdrawing amount: ${parseUnits(amount, token.decimals).toString()}`);
    try {
        setLoading(true);
        if (!account) {
            throw new Error("No account")
        }
        const redeemBag = await SpoolSDK.views.userInfo.getMinimumBurnRedeemBag({
            userAddress: account.toLowerCase(),
            vaultAddress: smartVaultAddress,
            assetsToWithdraw: [+amount]
        })
        const tx = await SpoolSDK.mutations.withdraw.redeem(redeemBag, account, false)
        await tx.wait()
    }
    catch (err) {
        console.error('Failed to withdraw:', err);
    }
    finally {
        setLoading(false);
    }
};
```

To check the maximum amount of assets that can be withdrawn from the smart vault, you can use the `getUserBalanceBreakdown` function from the `userInfo` view. By providing the user address and vault address as arguments, this function returns the user's balance breakdown, including the withdrawable amount.

```tsx
useEffect(() => {
    const fetchWithdrawable = async () => {
        const balanceBreakdownbalanceBreakdown = await SpoolSDK.views.userInfo.getUserBalanceBreakdown({
            userAddress: account?.toLowerCase() || "0x0",
            vaultAddress: smartVaultAddress
        })
        setWithdrawable(balanceBreakdown.withdrawableAssets[token.address])
    }

    fetchWithdrawable()
}, []);
```
#### 1.2. Full Withdrawal

To withdraw all assets from a smart vault, add another button to trigger the full withdrawal process and attach the `handleFullWithdraw` function to it.
This function calculates the redeem bag for the maximum amount of assets that can be withdrawn from the smart vault and calls the `redeem` function to withdraw the assets.
The `getMaxRedeemBag` function from the `userInfo` view calculates the redeem bag for the maximum amount of assets that can be withdrawn from the smart vault, if you provide the user address and vault address as arguments.

```tsx
// components/WithdrawInput.tsx
const handleWithdrawMax = async () => {
        console.log(`Regular withdrawing everything (${withdrawable})`);
        try {
            setLoading(true);
            if (!account) {
                throw new Error("No account")
            }
            const redeemBag = await SpoolSDK.views.userInfo.getMaxRedeemBag({
                userAddress: account.toLowerCase(),
                vaultAddress: smartVaultAddress
            })
            const tx = await SpoolSDK.mutations.withdraw.redeem(redeemBag, account, false)
            const recpt = await tx.wait()
            console.log("log", recpt)
        }
        catch (err) {
            console.error('Failed to withdraw:', err);
        }
        finally {
            setLoading(false);
        }
    };
```

#### 1.3. Fast Withdrawal

To perform a fast withdrawal, add a switch to the component to toggle between normal and fast withdrawal.
When the switch is turned on, the component should call the `redeemFast` perform a fast withdrawal.
Also, we need to adjust both the `handleWithdraw` and `handleWithdrawMax` functions to call the `redeemFast` function instead of the `redeem` function when the switch is turned on.

```tsx
// components/WithdrawInput.tsx
const handleWithdraw = async () => {
    console.log(`${fastWithdraw ? 'Fast' : 'Regular'} withdrawing amount: ${parseUnits(amount, token.decimals).toString()}`);
    try {
        setLoading(true);
        if (!account) {
            throw new Error("No account")
        }
        const redeemBag = await SpoolSDK.views.userInfo.getMinimumBurnRedeemBag({
            userAddress: account.toLowerCase(),
            vaultAddress: smartVaultAddress,
            assetsToWithdraw: [+amount]
        })
        if(fastWithdraw){
            const tx = await SpoolSDK.mutations.withdraw.redeemFast(redeemBag, account, await latestBlock())
            await tx.wait()
        }
        else {
            const tx = await SpoolSDK.mutations.withdraw.redeem(redeemBag, account, false)
            await tx.wait()
        }
    }
    catch (err) {
        console.error('Failed to withdraw:', err);
    }
    finally {
        setLoading(false);
    }
};

const handleWithdrawMax = async () => {
    console.log(`${fastWithdraw ? 'Fast' : 'Regular'} withdrawing everything (${withdrawable})`);
    try {
        setLoading(true);
        if (!account) {
            throw new Error("No account")
        }
        const redeemBag = await SpoolSDK.views.userInfo.getMaxRedeemBag({
            userAddress: account.toLowerCase(),
            vaultAddress: smartVaultAddress
        })
        if(fastWithdraw){
            const tx = await SpoolSDK.mutations.withdraw.redeemFast(redeemBag, account, await latestBlock())
            await tx.wait()
        }
        else {
            const tx = await SpoolSDK.mutations.withdraw.redeem(redeemBag, account, false)
            await tx.wait()
        }
    }
    catch (err) {
        console.error('Failed to withdraw:', err);
    }
    finally {
        setLoading(false);
    }
};
```

When you try out the withdrawal functionality, you can see the withdrawal amount in the "Pending withdrawal" section of the Balance Breakdown component on smart vault page, once you refresh the page.

![WithdrawInput](https://github.com/solidant/spool-v2-sdk-cookbook/blob/main/wiki/images/WithdrawInput.png)

### 2. Processing the Withdrawal

**Note:** This step is not required for fast withdrawals.

After initiating the regular withdrawal, you need to manually run the `flush->doHardWork->sync` workflow for handling deposits and withdrawals in Spool on Sepolia.
On the mainnet, this process is automated, but on Sepolia, you have to run the workflow manually.
You can read more about the workflow in the [Spool V2 SDK docs](https://sdk-v2-docs.spool.fi/).

To do that, you have to use the [Spool V2 Testnet: Utils](https://github.com/SpoolFi/spool-v2-testnet-utils).
Clone the repository and follow the instructions in the README to set up the environment and run the workflow.
Specifically, you will need to run the `full` script with your smart vault address as an argument to execute the workflow for the smart vault.

```bash
npm run full {SMART_VAULT_ADDRESS}
```

After running the workflow, you can see the updated list of claimable wNFT ids in the "Claimable wNFTs" section on the smart vault page.

### 3. Creating the Claim Component

As normal withdrawals require claiming, create a component named `ClaimInput.tsx` in the `components` directory.
Add the button to trigger the claim process. It is possible to only claim the withdrawal partially, but in this example, we will claim the full withdrawal amount, as this is the most common use case.
Call the `handleClaim` function on button click to claim the specified amount of assets from the smart vault.

```tsx
// components/ClaimInput.tsx
const handleClaim = async () => {
    console.log(`Claiming...`);
    try {
        setLoading(true);
        if (!account) {
            throw new Error("No account")
        }
        const balanceBreakdown = await SpoolSDK.views.userInfo.getUserBalanceBreakdown({
            userAddress: account.toLowerCase(),
            vaultAddress: smartVaultAddress
        })
        const claimableWNFTs = balanceBreakdown.claimableWNFTs
        const tx = await SpoolSDK.mutations.withdraw.claimWithdrawal(
            smartVaultAddress,
            claimableWNFTs.map(wNFT => wNFT.nftId),
            claimableWNFTs.map(input => 1000000),
            account
        )
        await tx.wait()
    }
    catch (err) {
        console.error('Failed to claim withdrawal:', err);
    }
    finally {
        setLoading(false);
    }
};
```

Add another function to check if the user has any claimable wNFTs before enabling the claim button using the useEffect hook and data from `getUserBalanceBreakdown`.

```tsx
useEffect(() => {
        const fetchClaimable = async () => {
            const balanceBreakdown = await SpoolSDK.views.userInfo.getUserBalanceBreakdown({
                userAddress: account?.toLowerCase() || "0x0",
                vaultAddress: smartVaultAddress
            })
            setHasClaimable(!!balanceBreakdown.claimableWNFTs.length)
        }

        fetchClaimable()
    }, []);
```

Try out the withdrawal and claim functionality in your Next.js project. You should be able to withdraw assets from the smart vault and claim them successfully.

![ClaimInput](https://github.com/solidant/spool-v2-sdk-cookbook/blob/main/wiki/images/ClaimInput.png)