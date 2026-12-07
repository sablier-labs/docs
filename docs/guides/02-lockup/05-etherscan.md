---
id: "etherscan"
sidebar_position: 5
title: "Etherscan Operations"
---

# Etherscan: Manual Operations

## Introduction

Just like any other open protocol, Lockup can be interacted with directly through a blockchain explorer like Etherscan.

In this guide, we will show you how to create a stream and withdraw from a stream by manually interacting with the
Lockup Core contracts on Etherscan.

If you're interested in interacting with Legacy contracts, please refer to this
[article](https://blog.sablier.com/operating-the-sablier-v1-protocol-manually/).

## Creating a Stream

### Prerequisites

Before being able to create a stream using the Lockup Core contracts you need to have granted a sufficient token
allowance. See the [Allowances](#prerequisite-erc20-allowances) section below for a guide on how to do that.

### Step 1: Go to contract page

Head over to our [deployments](/guides/lockup/deployments) list to pick the contract address you want to interact with.
This tutorial uses
[Lockup v4.0 on Ethereum Sepolia](https://sepolia.etherscan.io/address/0xe61cb9153356419bdaD0A8767c059f92d221a3C4#writeContract).
The screenshots show an earlier release. Use the addresses and inputs in the text for v4.0.

Once you find the right contract, click on the address to access its explorer's page. Click on the "Contract" tab, and
then on the "Write Contract" sub-tab.

![Etherscan 01](/img/etherscan-tutorial/01.webp)

![Etherscan 02](/img/etherscan-tutorial/02.webp)

You can now connect your wallet to the interface by clicking on "Connect to Web3".

![Etherscan 03](/img/etherscan-tutorial/03.webp)

### Step 2: Fill in parameters

We will now proceed to create our first stream. Let's go with the following parameters:

- a Lockup Linear stream
- and a deposit of 100 DAI
- starting Jan 1, 2026 at 10:00 UTC
- ending Jan 1, 2027 at 10:00 UTC
- with 2 DAI unlocking at the cliff on Jan 24, 2026 at 13:33:20 UTC
- no token unlock at start time
- cancelable
- and transferable

As the start and end date are fixed, we'll be using the
[`createWithTimestampsLL`](/reference/lockup/contracts/interfaces/interface.ISablierLockupLinear#createwithtimestampsll)
method. Please note that using
[`createWithDurationsLL`](/reference/lockup/contracts/interfaces/interface.ISablierLockupLinear#createwithdurationsll)
is also possible if you specify durations instead of the timestamps.

Open `createWithTimestampsLL` and fill in the stream details.

:::note

All functions are marked as `payable`, however, its entirely optional to attach any value (in native token) to the
transaction. For this example, we will not be attaching any value and therefore `payableAmount(ether)` will be 0.

:::

![Etherscan 04](/img/etherscan-tutorial/04.webp)

```json
{
  "sender": "0xb1bEF51ebCA01EB12001a639bDBbFF6eEcA12B9F",
  "recipient": "0xf26994E6Af0b95cCa8DFA22A0BC25E1f38a54C42",
  "depositAmount": "100000000000000000000",
  "token": "0x776b6fC2eD15D6Bb5Fc32e0c89DE68683118c62A",
  "cancelable": true,
  "transferable": true,
  "timestamps": [1767261600, 1798797600],
  "shape": "",
  "unlockAmounts": ["0", "2000000000000000000"],
  "granularity": 1,
  "cliffTime": 1769261600
}
```

If Etherscan shows a single field for the `params` tuple, paste this array into that field.

```json
[
  "0xb1bEF51ebCA01EB12001a639bDBbFF6eEcA12B9F",
  "0xf26994E6Af0b95cCa8DFA22A0BC25E1f38a54C42",
  "100000000000000000000",
  "0x776b6fC2eD15D6Bb5Fc32e0c89DE68683118c62A",
  true,
  true,
  [1767261600, 1798797600],
  ""
]
```

Enter the remaining arguments in their own fields.

| Field           | Value                          |
| :-------------- | :----------------------------- |
| `unlockAmounts` | `["0", "2000000000000000000"]` |
| `granularity`   | `1`                            |
| `cliffTime`     | `1769261600`                   |

Before signing, paste the start, end, and cliff timestamps into
[Aarrange's epoch converter](https://aarrange.com/epoch-converter), one per line. Check that each UTC date and time
matches your intended schedule.

:::tip

In case of a tuple, ensure to follow the best practices:

1. Use square brackets
2. Wrap addresses in double quotes
3. Wrap large numbers in quotes

Follow [this guide](https://info.etherscan.com/understanding-the-required-input-formats-for-read-write-contract-tab/)
from Etherscan to learn how to correctly format input data for Write Contract tab.

:::

To create the same stream with the
[Sepolia batch contract](https://sepolia.etherscan.io/address/0xd4ddc49F9D03a48293b5c8d89Cc210Af49d03D72#writeContract),
open [`createWithTimestampsLL`](/reference/lockup/contracts/contract.SablierBatchLockup#createwithtimestampsll). Enter
the v4.0 Lockup address in `lockup`, the DAI address in `token`, and the following array in `batch`.

![Etherscan 08](/img/etherscan-tutorial/08.webp)

```json
[
  [
    "0xb1bEF51ebCA01EB12001a639bDBbFF6eEcA12B9F",
    "0xf26994E6Af0b95cCa8DFA22A0BC25E1f38a54C42",
    "100000000000000000000",
    true,
    true,
    [1767261600, 1798797600],
    1769261600,
    ["0", "2000000000000000000"],
    1,
    ""
  ]
]
```

#### Sender

If the stream is cancelable, the sender is the wallet that will have the ability to cancel and renounce the stream. But
if the stream is non-cancelable, the sender cannot cancel the stream.

Most users will set their own wallet address as the sender.

#### Recipient

The address you want to stream tokens to. The owner of this address is the stream recipient and will receive tokens on
[withdraw](#withdrawing-from-a-stream).

#### Deposit Amount

Enter the deposit in the token's smallest unit. DAI has 18 decimals, so enter `100000000000000000000` for the 100 DAI
deposit in this example.

#### Token

The token is the contract address of the ERC-20 token being streamed. You can obtain this from the
[Sablier Interface](#step-1-go-to-token-page) or from
[Etherscan explorer](https://sepolia.etherscan.io/token/0x776b6fc2ed15d6bb5fc32e0c89de68683118c62a). Please double check
the token address is correct before continuing.

#### Cancelable

This field indicates whether or not you want the stream to be cancelable. This can be set to either `true` or `false`.
If set to true, the stream will be cancelable.

You can make a cancelable stream non-cancelable after the stream has been created, but if it's a non-cancelable stream,
it cannot become cancelable post-creation.

#### Transferable

The `transferable` field indicates whether the NFT owner is allowed to transfer the NFT or not. This can be set to
either `true` or `false`.

This flag cannot be changed later.

#### Timestamps

Enter the stream's start and end times in that order, both as Unix timestamps in **seconds**. Use
[Aarrange's epoch converter](https://aarrange.com/epoch-converter) to convert your UTC dates to seconds.

#### Shape

The shape field can be used to specify the shape of the stream that you want the User Interface to display. This is an
optional field and can be left empty.

#### Unlock Amounts

The `unlockAmounts` field contains the amount of tokens that will be unlocked at the start time and at the cliff time.
For this example, we do not want to unlock any amount at the start time, however, we want to unlock 2 DAI at the cliff
time.

#### Cliff Time

If you prefer to not have a cliff, you can simply set the cliff time to 0. If, however, you want to have a cliff, fill
in the timestamp for the cliff there.

#### Granularity

The `granularity` field defines the smallest step in time (in seconds) between two consecutive token unlocks. For
example, a granularity of `1` means tokens unlock every second (standard linear behavior), while `604800` means tokens
unlock weekly in discrete steps.

A value of `0` is a sentinel value that is equivalent to 1 second. For most standard linear streams, set this to `1`.

:::caution

Inside tuples/arrays (the `[ ... ]` structures in the example) make sure that you:

- Use square brackets
- Wrap addresses in double quotes, i.e. `" "`

:::

Once the data is filled, and after you double-checked, click on the "Write" button and confirm the transaction in your
wallet. That's all! You are done. You can now head over to the [Sablier Interface](https://app.sablier.com), connect
your wallet, and your stream should appear like this:

![Etherscan 05](/img/etherscan-tutorial/05.webp)

#### How about [`createWithDurationsLL`](/reference/lockup/contracts/abstracts/abstract.SablierLockupLinear#createwithdurationsll)?

For the durations version, we'll replace the `timestamps` and `cliffTime` parameters with a single `durations` parameter
to represent the total duration of the stream (in seconds) and the duration of the cliff (in seconds).

```json
{
  "granularity": 1,
  "durations": [0, 864000] // no cliff and a total duration of 10 days
}
```

| Total Duration | Cliff Duration | [Cliff, Total]    |
| :------------- | :------------- | ----------------- |
| 10 days        | no cliff       | `[0, 864000]`     |
| 10 days        | 1 day          | `[86400, 864000]` |

## Withdrawing from a Stream

### Prerequisites

To withdraw from a stream using Etherscan, you will need to obtain the stream's ID. To obtain this without the Sablier
Interface, find the transaction which created the stream on Etherscan. Here's an
[example](https://sepolia.etherscan.io/tx/0x1346d7bcb82b70f20e35ed2d404b0b65593344cf54b4b402af170434799e40cf) of what it
should look like.

Once found, you will see the stream ID between the two brackets. Note that stream ID and "Token ID" are the same thing.

:::info

Anyone can withdraw on your behalf if they pay the gas fee. When a third party withdraws, the recipient is the only
allowed withdrawal address. However, if you withdraw yourself, you can choose to withdraw to any other address. You can
read more about this advanced feature [here](/reference/lockup/access-control#overview).

:::

![Etherscan 06](/img/etherscan-tutorial/06.webp)

### Step 1: Go to contract page

Head over to our [deployments](/guides/lockup/deployments) list and select the contract address you want to interact
with.

Once you find the right contract, click on the address to access its explorer's page. Click on the "Contract" tab, and
then on the "Write Contract" sub-tab.

![Etherscan 01](/img/etherscan-tutorial/01.webp)

![Etherscan 02](/img/etherscan-tutorial/02.webp)

You can now connect your wallet to the interface by clicking on "Connect to Web3".

![Etherscan 03](/img/etherscan-tutorial/03.webp)

### Step 2: Fill in parameters

Head over to the **`withdraw`** method, and fill in the data.

![Etherscan 07](/img/etherscan-tutorial/07.webp)

```json
{
  "streamId": 1,
  "to": "0xb1bEF51ebCA01EB12001a639bDBbFF6eEcA12B9F",
  "amount": 100000000000000000000
}
```

#### Stream ID

The `streamId` is the value you have previously located in the transaction in which the stream was created.

#### To

The `to` field is there for the stream recipient's address. This will most likely be your own wallet, but you can also
choose to withdraw these funds to another wallet (e.g. a separate cold wallet) if you are the stream's recipient. If you
are not the stream recipient, it MUST be the address of the recipient.

#### Amount

This represents the amount of tokens that you want to withdraw, **DECIMALS INCLUDED**. For example, if the token you are
looking to withdraw has 18 decimals, you will need to add eighteen zeros after the amount. Let's say you want to
withdraw 100 DAI like in this example, you will need to put in `100000000000000000000`. Oh, and make sure that the
amount has already been streamed, you cannot withdraw funds that haven't yet been streamed over to you.

Once ready, click on the "Write" button, and confirm the transaction in your wallet. You are done!

---

Apart from the main flows, you may be required to do some other actions, usually listed as prerequisites.

## Prerequisite: ERC20 Allowances

Before interacting directly with the Lockup [contracts](/guides/lockup/deployments) to
[create a stream](#creating-a-stream) you will need to manually grant proper ERC20 allowances.

### Step 1: Go to token page

Open the Etherscan page for the token you want to stream. For this example, use
[Sepolia DAI](https://sepolia.etherscan.io/token/0x776b6fC2eD15D6Bb5Fc32e0c89DE68683118c62A).

:::info

To get the address of an asset in the [Sablier Interface](/apps/features/overview), you can click on its name in the
token list dialog or find an existing stream with that token and click on the icon inside the stream circle.

![Etherscan 09](/img/etherscan-tutorial/09.webp) ![Etherscan 10](/img/etherscan-tutorial/10.webp)

:::

### Step 2: Go to `approve`

Next, look for the "Contract" tab and the "Write Contract" sub-tab.

Select `approve` on the token contract. It takes two inputs.

1. The spender
2. The amount

:::tip

Some tokens like [USDC](https://etherscan.io/token/0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48?a=#writeProxyContract) or
[AAVE](https://etherscan.io/token/0x7fc66500c84a76ad7e9c93437bfc5ac33e2ddae9?a=#writeProxyContract) are upgradeable and
use a proxy pattern. For these, you have to use the "Write as Proxy" tab.

:::

### Step 3: Send transaction

For a direct call, approve the [SablierLockup](/guides/lockup/deployments) contract as the spender, as shown below. For
a batch, approve the SablierBatchLockup contract for the sum of the deposits.

As for the amount, you'll have to pad it with the right number of decimals. For DAI, that's 18 decimals, so a value of
`100` will turn into `100 * 1e18` (100 followed by 18 zeroes). For USDC, that's 6 decimals, so a value of `100` will
turn into `100 * 1e6` (100 followed by 6 zeroes). The same logic applies to the [deposit amounts](#deposit-amount) when
creating the stream.

```json
{
  "spender": "0xe61cb9153356419bdaD0A8767c059f92d221a3C4",
  "amount": "100000000000000000000"
}
```

![Etherscan 11](/img/etherscan-tutorial/11.webp)

Before clicking on the "Write" button to submit your allowance update, make sure to connect your wallet to the interface
by clicking on "Connect to Web3".
