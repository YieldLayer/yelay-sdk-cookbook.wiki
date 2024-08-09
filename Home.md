# Spool V2 SDK Cookbook 🍲

## Introduction

Welcome to the Spool V2 SDK Cookbook! This cookbook is a guide to using the [Spool V2 SDK](https://www.npmjs.com/package/@spool.fi/spool-v2-sdk). It is a simple [Next.js](https://nextjs.org/) project, that allows you to test out the most common use cases when interacting with the Spool V2 protocol.

The cookbook currently contains recipes for the following use cases:
- depositing,
- withdrawing,
- managing offchain rewards,

with more coming soon.

## Getting Started

### Setting Up the Environment

To get started, clone this repository and run the following commands:

```bash
npm install
```

This will install all the dependencies required to run the cookbook.

Next, create a `.env` file in the root of the project, and fill in the following fields:

```bash
NEXT_PUBLIC_SPOOL_SMART_VAULT_MANAGER_ADDRESS=0x...
NEXT_PUBLIC_SEPOLIA_RPC_URL=your_rpc_url
NEXT_PUBLIC_SEPOLIA_SUBGRAPH_URL=https://gateway-testnet-arbitrum.network.thegraph.com/api/$API_KEY/subgraphs/id/J5s1Q5ECEuvcyr8hfCVJxdebmwiQTGWbNGXu8GLfnSBj
```

- `NEXT_PUBLIC_SPOOL_SMART_VAULT_MANAGER_ADDRESS` is the address of the Spool SmartVaultManager contract on the network you want to interact with. For the Spool V2 Sepolia testnet, use the one, provided in the [Spool V2 SDK documentation](https://sdk-v2-docs.spool.fi/) under section "Setting up the SDK".
- `NEXT_PUBLIC_SEPOLIA_RPC_URL` is the RPC URL for the Sepolia testnet.
- `NEXT_PUBLIC_SEPOLIA_SUBGRAPH_URL` is the subgraph URL for the Sepolia testnet. Please, check the [Spool V2 SDK documentation](https://sdk-v2-docs.spool.fi/) to learn how to get the API key. You can find the info in the "Setting up the SDK" section, under "Decentralized subgraph option".

### Checking the Addresses

Before you run the cookbook, you need to check the addresses of the smart contracts on the Sepolia testnet. You can find the current addresses in the [Spool V2 SDK documentation](https://sdk-v2-docs.spool.fi/) under the "Setting up the SDK" section, specifically under "Example 2: test Spool integration on Sepolia testnet" subsection.
Go to `src/context.SpoolSDKContext.ts` and verify the addresses of the smart contracts in the `contractAddresses` object match with the ones from the documentation.

```typescript
const contractAddresses = {
    11155111: {
        ISmartVaultManager: '0x...',
        IDepositSwap: '0x...',
        ISmartVaultFactory: '0x...',
        IRewardManager: '0x...',
        IStrategyRegistry: '0x...',
        ISpoolLens: '0x...',
    },
}
```

Do the same for the required URLs in the same file and update the `config` object if necessary.

### Running the Cookbook

To run the cookbook, run the following command:

```bash
npm run dev
```

This will start the Next.js server, and you can access the cookbook at `http://localhost:3000`.

### Minting Tokens for Testing

Before you can start using the cookbook, you need to get some Sepolia ETH to pay for the gas fees and mint an ERC20 token to deposit and withdraw.

### Mint Sepolia ETH

- Go to: https://testnetbridge.com/sepolia.
- Connect your wallet where you hold sufficient ETH.
- Enter an amount that yields a couple Sepolia ETH.
- Confirm the transaction.
- After that you can send Sepolia ETH to other wallets if you don't want to use the cookbook with the wallet you made the purchase with.

### Mint ERC20 Token

In this example, we will mint the `USDC` token. To mint the `USDC` token:
- Go to our Sepolia USDC smart contract page: https://sepolia.etherscan.io/token/0xa6b92FCD4Ee124353C8A6AcF1Edb574F46F3f8DF#writeContract to get to Write Contract page.
- Click on `Connect to Web3` and connect your wallet using Metamask.
- Click on the `mint` function.
- Enter the address of the wallet you will use for depositing and withdrawing.
- Enter the amount you want to mint (e.g., `1000000` for 1000 USDC).
- Click on `Write`.
- Confirm the transaction in Metamask.
- Wait for the transaction to be confirmed.
- You should now have the USDC token in your wallet.

### Using the Cookbook

After you have minted the tokens, you can start using the cookbook.
Run the Next.js server and navigate to `http://localhost:3000` in your browser.
The page will display a list of smart vaults. You can click on a smart vault to view the details and perform actions like depositing and withdrawing.
From the navigation bar, you can also go to the "Rewards" page, where you can manage offchain reward configurations of the vaults the connected address owns.
On the right side of the navigation bar, you will see the "Connect Wallet" button. Click on it to connect your wallet using Metamask.

![vaults list](https://github.com/solidant/spool-v2-sdk-cookbook/blob/main/wiki/images/vaults-list.png)