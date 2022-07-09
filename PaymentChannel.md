# Payment channel protocol analysis

## TLDR
To protect both honest client/provider while discourage malicious client/provider, one potential way is to let the payment channel have several constraints:

1. Minimum settling/collection height for the provider.
2. Minimum total balance.
3. Minimum redeemed amount upon settling.

Point 1 above is used to discourage malicious provider while point 2 and point 3 are used to protect honest provider. To understand the rational behind these points, check the following.

## Game theory analysis

First, let's do a quick recap of the [existing payment channel actor](https://spec.filecoin.io/systems/filecoin_token/payment_channels/#section-systems.filecoin_token.payment_channels) in filecoin. 

There are four messages/actions user can do to interact with the payment channel actor: `Create`, `Update`, `Settle` and `Collect`. 

Payment sender can `Create` a payment channel with some balance to a certain recipient. Payment sender can then sign and send voucher to the payment recipient for micro-payment. When a payment channel is no longer in use, either the sender or the recipient can `Settle` the payment channel and after a certain period of time (12 hours in filecoin mainnet), either party can choose to `Collect` the payment channel to claim received balance/unused balance. Rceipient can `Update` the payment channel before the channel is settled to update the channel state.

After a channel is created, a provider has five rational on chain actions: 

[](No actions), [`Update`], [`Update`, `Collect`], [`Settle`, `Update`], [`Settle`, `Update`, `Collect`] 

while a client has four rational on chain actions: 

[](No actions), [`Settle`], [`Collect`] and [`Settle`, `Collect`].

### Provider point of view

Let's first try to analyze from honest provider point of view:

Assume the gas involved in `Create`, `Update`, `Settle`, `Collect` to be $g1, $g2, $g3, $g4 respectively.