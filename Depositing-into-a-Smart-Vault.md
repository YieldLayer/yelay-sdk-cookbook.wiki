This recipe explains how to deposit assets into a smart vault using the Spool v2 SDK within a Next.js frontend project.
We assume you have already set up your project and created a smart vault (referred to as Smart Vault "My New Vault" in this example) via [Spool's native Sepolia dApp](https://sepolia.dev.spool.fi/).

## Prerequisites

Before diving into the code, ensure you have done the following:

1. Cloned this repository and installed the dependencies.
2. Configured the Spool SDK using Sepolia contract addresses and .env file with the necessary environment variables.
3. Created the smart vault and noted its address.

## Step-by-Step Guide

### 1. Creating the Approve Component

Before depositing assets into a smart vault, you need to approve the Spool SmartVaultManager contract to spend the assets on your behalf. Create a component named `ApproveInput.tsx` in the `components` directory.
Add the input field for the approval amount and a button to trigger the approval process.
Call the `handleApprove` on button click to approve the SmartVaultManager contract to spend the specified amount of assets.
The `approve` function accepts the token address and the amount to approve in the smallest unit of the token as arguments.

```tsx
// components/ApproveInput.tsx
const handleApprove = async () => {
    console.log(`Approving amount: ${amount}`);
    try {
        setLoading(true);
        await approve(token.address, BigNumber.from(amount).mul(BigNumber.from(10).pow(token.decimals)).toString());
        await fetchAllowance();
    }
    catch (err) {
        console.error('Failed to approve:', err);
    }
    finally {
        setLoading(false);
    }
};
```

To be able to see how much of the token you have approved, you can fetch the allowance using the `fetchAllowance` function. This function calls the `checkAllowance` function from the web3 context to get the amount of the token you have approved for the SmartVaultManager contract in the smallest unit of the token.
The function accepts the token address and the account address as arguments.

```tsx
// components/ApproveInput.tsx
const fetchAllowance = useCallback(async () => {
    try {
        setLoading(true);
        if (account) {
            const allowance = await checkAllowance(token.address, account);
            setAllowance(allowance);
        }
    } finally {
        setLoading(false);
    }
}, [account, checkAllowance, token.address]);
```

![ApproveInput](https://github.com/solidant/spool-v2-sdk-cookbook/blob/main/wiki/images/ApproveInput.png)

### 2. Creating the Deposit Component

After approving the SmartVaultManager contract to spend the assets on your behalf, you can deposit the assets into the smart vault. Create a component named `DepositInput.tsx` in the `components` directory.
Add the input field for the deposit amount and a button to trigger the deposit process.
Call the `handleDeposit` on button click to deposit the specified amount of assets into the smart vault.

```tsx
// components/DepositInput.tsx
const handleDeposit = async () => {
    console.log(`Depositing amount: ${parseUnits(amount, token.decimals).toString()}`);
    try {
        setLoading(true);
        if (!account) {
            throw new Error('No account found');
        }
        const depositBag: DepositBagStruct = {
            smartVault: token.address,
            assets: [amount],
            receiver: account,
            referral: ethers.constants.AddressZero,
            doFlush: false,
        };
        const tx = await SpoolSDK.mutations.swapAndDeposit.deposit(depositBag)
        await tx.wait();
    }
    finally {
        setLoading(false);
    }
};
```

Because you cannot deposit more than the approved amount, you can check the allowance before depositing the assets. If the allowance is less than the deposit amount, you can disable the deposit button.
Create a function `needsApproal` to check if the allowance is less than the deposit amount.
The function utilizes the same `checkAllowance` function from the web3 context as the one used in the `fetchAllowance` function from the `ApproveInput` component.

```tsx
// components/DepositInput.tsx
const fetchAllowance = useCallback(async () => {
    try {
        setLoading(true);
        if (account) {
            const allowance = await checkAllowance(token.address, account);
            setAllowance(allowance);
            setNeedsApproval(BigNumber.from(allowance).lt(BigNumber.from(amount || '0').mul(BigNumber.from(10).pow(token.decimals))));
        }
    }
    catch (err) {
        console.error('Failed to fetch allowance:', err);
    }
    finally {
        setLoading(false);
    }
}, [account, amount]);
```

When you try out the deposit functionality, you can see the deposit amount in the "Pending assets" section of the Balance Breakdown component on smart vault page, once you refresh the page.
Also, the deposit NFT id will be displayed in the "Pending dNFTs" section.

![DepositInput](https://github.com/solidant/spool-v2-sdk-cookbook/blob/main/wiki/images/DepositInput.png)

### 3. Processing the Deposit

After you deposit the assets into the smart vault, you have to manually run the `flush->doHardWork->sync` workflow for handling deposits and withdraws in Spool.
On the mainnet, this process is automated, but on the Sepolia, you have to run the workflow manually.
You can read more about the workflow in the [Spool V2 SDK docs](https://sdk-v2-docs.spool.fi/).

To do that, you have to use the [Spool V2 Testnet: Utils](https://github.com/SpoolFi/spool-v2-testnet-utils).
Clone the repository and follow the instructions in the README to set up the environment and run the workflow.
Specifically, you will need to run the `full` script with your smart vault address as an argument to execute the workflow for the smart vault.

```bash
npm run full {SMART_VAULT_ADDRESS}
```

After running the workflow, you can see the updated balance in the smart vault page, under "Withdrawable Assets", along with the updated dNFT id in the "Withdrawable dNFTs" section.
