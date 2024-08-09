This recipe will guide you through the process of managing offchain rewards for a vault using the Spool v2 SDK.
We assume you have already set up your project, created a smart vault via [Spool's native Sepolia dApp](https://sepolia.dev.spool.fi/) and made a deposit into that vault, either using the dApp or using the [deposit recipe](https://github.com/solidant/spool-v2-sdk-cookbook/wiki/Depositing-into-a-Smart-Vault).

## Prerequisites

Before diving into the code, ensure you have done the following:

1. Cloned this repository and installed the dependencies.
2. Ownership: You must be the owner of at least one vault (the simplest way to be the owner is by creating a vault).
3. Deposit: You must have made a deposit into the vault.

## Step-by-Step Guide

### Adding New Reward Configuration

To add a new offchain reward configuration, you need to create a form where you can specify the reward parameters:
- smart vault address the reward is for,
- reward token name,
- amount of the token you want to distribute (you choose the size of the reward pool),
- when do you want the distribution to end

Call the `handleAddReward` function on button click to add the reward configuration. Another parameter that you cannot set in the form, but is set statically, is `networkName`, which is set to `offchain_s` for offchain rewards on Sepolia network.

```typescript
// components/AddRewardInput.tsx
const handleAddReward = async () => {
        const selected = ownedSmartVaults.find(vault => vault.smartVault.name === selectedVault)?.smartVault;
        const selectedAddress = selected?.address;
        if (selectedAddress) {
            try {
                console.log('Adding reward...');
                setLoading(true);
                const endTimeInSeconds = Math.floor(new Date(endTimestamp).getTime() / 1000);
                const amountInUnits = parseUnits(amount, selected?.assetGroup.tokens[0].decimals);
                await SpoolSDK.mutations.rewards.addOffChainReward('offchain_s', selectedAddress, tokenName, endTimeInSeconds, amountInUnits)
            } catch (error) {
                console.error('Error adding reward:', error);
            } finally {
                setLoading(false);
            }
        }
    };
```

In the form, you will select the right smart vault (from which the connected address is the owner), set an arbitrary reward token name, the arbitrary amount of the offchain token you want to distribute and the end date of the distribution. Then call the handleAddReward function when the user submits the form. Metamask window will pop up to confirm the transaction and the reward gets added to the vault.

![AddRewardInput](https://github.com/solidant/spool-v2-sdk-cookbook/blob/main/wiki/images/AddRewardInput.png)

### Displaying Existing Reward Configurations

Once rewards are configured, you might want to view the existing configurations.
Create a component named `RewardConfigurations.tsx` in the `components` directory to fetch and display the list of existing reward configurations for the vaults you own. What you need is to make a selector that allows you to choose one of the vaults you own and then display the reward configurations for that vault.

Set the function `fetchConfigurations` to run when the component is mounted. The function will fetch all reward configurations on the Sepolia network and filter them by the selected vault address.

```typescript
// components/RewardConfigurations.tsx
useEffect(() => {
        const fetchConfigurations = async () => {
            if (selectedVault) {
                try {
                    const response = await spoolSDK.views.rewards.getAllRewardConfigs("offchain_s");
                    const filteredConfigurations = response.configurations.filter(config => config.vaultAddress === selectedVault);
                    setConfigurations(filteredConfigurations);
                } catch (err) {
                    console.error(err);
                }
            }
        };

        fetchConfigurations();
    }, [selectedVault, spoolSDK]);
```

After you have added a new reward configuration, you can refresh the page, go to `RewardConfigurations` component. There, you can select the vault for which you want to see the reward configurations. The configurations will be displayed in a list.
The list will feature active and expired configuration. You can simply check if the configuration is active by comparing its `endTime` value to current timestamp.

![RewardConfigurations](https://github.com/solidant/spool-v2-sdk-cookbook/blob/main/wiki/images/RewardConfigurations.png)

### Displaying Users that Have Received the Rewards

To track the users who have received rewards, you can create another component that lists these users along with the amounts they have received.
Create a component named `UsersWithRewards.tsx` in the `components` directory and add a selector that allows you to choose one of the vaults you own. The component will display a list of users who have received rewards from the selected vault.
Set the function `fetchRewards` to run when the component is mounted. The function will fetch all users with rewards on the Sepolia network and filter them by the selected vault address.

```typescript
// components/UsersWithRewards.tsx
useEffect(() => {
        const fetchRewards = async () => {
            if (selectedVault) {
                try {
                    const response = await spoolSDK.views.rewards.getOffChainRewards('offchain_s');
                    const filteredRewards = response.rewards.filter(reward => reward.vaultAddress === selectedVault);
                    setRewards(filteredRewards);
                } catch (err) {
                    console.error(err);
                }
            }
        };

        fetchRewards();
    }, [selectedVault, spoolSDK]);
```

After you have selected a vault, the component will display a list of users who have received rewards from that vault, along with the reward name and its amount.

![UsersWithRewards](https://github.com/solidant/spool-v2-sdk-cookbook/blob/main/wiki/images/UsersWithRewards.png)

### Changing Reward Rate of Existing Configurations

In this section, we will cover how to change the reward rate of existing configurations for a selected vault. This includes providing an interface to input the new reward rate and submitting the change.  

#### Changing Reward Rate
To change the reward rate of an existing configuration, we use the `ChangeRewardRateInput` component.
This component provides an input field for the new reward rate and a button to submit the change. We are going to include the component in the `RewardConfigurations` component. The component should receive the existing reward configuration as a prop.
On button click, the `handleRecalculateClick` function is called to change the reward rate of the configuration. The function calls the `recalculateOffchainRewards` mutation from the Spool SDK, passing the new reward rate and the updated offchain reward configuration, along with the statically set network name.
The component can then be included in each row of the reward configurations list.
    
```typescript
const handleRecalculateClick = async () => {
        if (+newRewardRate > 1) {
            try {
                console.log('Recalculate reward rate...');
                setLoading(true);
                const updatedRewardConf = {
                    ...rewardConfiguration,
                    rewardRate: newRewardRate
                };
                const tx = await SpoolSDK.mutations.rewards.recalculateOffchainRewards('offchain_s', updatedRewardConf)
                if (!tx.error){
                    console.log('Reward rate recalculated successfully');
                }
            } catch (error) {
                console.error('Error adding reward:', error);
            } finally {
                setLoading(false);
            }
        }
    };
```

After you input the new reward rate and click the button, the Metamask window will pop up to confirm the transaction. The reward rate of the configuration will be updated. To see the changes, you can refresh the page and go to the `RewardConfigurations` component.

![ChangeRewardRateInput](https://github.com/solidant/spool-v2-sdk-cookbook/blob/main/wiki/images/ChangeRewardRateInput.png)