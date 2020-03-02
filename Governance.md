## Help build the future of Enigma!

Governance is the process by which users of the Enigma Blockchain agree to implement software upgrades, change parameters of the network, and support related projects. This is done through voting on proposals, which are submitted by SCRT holders.

### Parameters
* Deposit Period: **1 week**
* Voting Period: **1 week**
* Minimum Deposit: **1000 SCRT**
* Quorum: **33.4%**
* Threshold: **50%**
* Veto: **33.4%**

Users make proposals to the Enigma network by submitting text with a deposit. Others may deposit SCRT during this 1-week deposit period. If the minimum deposit (1000 SCRT) is reached, the 1-week voting period will begin.

Voters can choose between four options: `Yes`, `No`, `NoWithVeto` and `Abstain`.

NoWithVeto is like a stronger No vote including veto power. This enables a minority to reject majority rule if more than 33.4% of the participating tokens vetoed the decision. The Abstain option allows voters to signal that they do not intend to vote in favor or against the proposal but accept the result of the vote.

At the end of the voting period, a proposal is accepted IFF:
  - `(YesVotes / (YesVotes+NoVotes+NoWithVetoVotes)) > 1/2` ([threshold](https://github.com/enigmampc/EnigmaBlockchain/blob/b0792cc7f63a9264afe5de252a5821788c21834d/enigma-1-genesis.json#L1864))
  - `(NoWithVetoVotes / (YesVotes+NoVotes+NoWithVetoVotes)) < 1/3` ([veto](https://github.com/enigmampc/EnigmaBlockchain/blob/b0792cc7f63a9264afe5de252a5821788c21834d/enigma-1-genesis.json#L1865))
  - `((YesVotes+NoVotes+NoWithVetoVotes) / totalBondedStake) >= 1/3` ([quorum](https://github.com/enigmampc/EnigmaBlockchain/blob/b0792cc7f63a9264afe5de252a5821788c21834d/enigma-1-genesis.json#L1863))

**Deposits can be recovered if the proposal never entered a voting period or if it was rejected without a veto. When a proposal is vetoed, deposits are burned.**

### [How to Participate in On-Chain Governance](https://github.com/enigmampc/EnigmaBlockchain/blob/master/docs/using-governance.md)

For more information about this governance system and how it works, please refer to the [gov module specification](https://github.com/cosmos/cosmos-sdk/tree/master/x/gov/spec) and share ideas or questions using the [governance category](https://forum.enigma.co/c/governance) on the dev forum.