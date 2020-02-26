# Secret Contracts

We are exploring ways to bring Secret Contract functionality to the Enigma Blockchain. One approach is to integrate secret contracts into the chain directly. This means that every validator performs every secret computation and achieves consensus on the results. This would be a "Layer-1" network, which accepts encrypted inputs, performs computations privately, and returns public outputs on-chain. There would be a public, shared state across all validator nodes, enabling them to reach consensus. This approach would require bringing a WASM-based runtime into the Enigma Blockchain.

## Motivation

* Consensus means we have strong correctness guarantees on each computation.
* This approach has good data availability, as each task is available to every validator.
* We will make minimal changes to developer-facing abilities of Secret Contracts.
* This implementation meets requirements for existing products such as Salad, games, and secret benchmarking.
* We can reduce centralized components like a key management node, which was present in Discovery.
* We see a clear path to mitigate some of the challenges, including a shared on-chain state, randomness, and network-wide encryption/decryption.

## Implications

### Shared On-Chain State

In our described approach, shared on-chain state is a major design element. State is shared across all nodes on-chain, who reach consensus on the results of every computation. Shared state improves on availability and correctness metrics compared to Discovery, where one worker would be responsible for a secret contract for a given epoch.

Secret contracts still work with encrypted inputs. Therefore each validator node must be able to decrypt the user’s encrypted inputs. We can do this through the creation of a network-wide encryption key (see “encryption and decryption” section). This also means that each validator needs to be able to reach consensus on the output. Because good encryption is non-deterministic (the same data encrypted twice should not output the same result) this means that at least initially, output results will be public.

### Encryption and Decryption

Each validator node must be able to decrypt the encrypted inputs. We can do this through the creation of a network-wide encryption key. A “genesis validator” will be tasked with creating a shared keypair, where the private key is shared between validators when they are securely brought online and the public key is used to encrypt the data inputs to the secret contracts. While this approach reduces centralization of a key management node (used in the Discovery design), it does increase the impact of an enclave being compromised. We will continue to research ways to address this risk.

### Randomness

SGX-based randomness is not deterministic, meaning each validator will get a different result if asked to create a random number. One way to provide randomness (a frequently required service for our products) is to include a random seed with the shared keypair created within the enclave for the genesis validator. This way, we would be able to provide pseudo-randomness while still enabling validators to achieve consensus on the result.

### Future Optimizations
* Enabling encrypted outputs on-chain
* Implicit key-rotation
* Incentives for new validators
* Pseudo-randomness

## Moving Forward

We plan to raise a proposal for integrating a network update within the next six months. This proposal would be voted on by the active validators supporting the Enigma network. Moving the Enigma protocol consensus layer from Ethereum to an independent, fast blockchain was a necessary step to deliver better infrastructure to developers and securing the protocol long-term.

We will update the community on our design decisions via public channels. Once we have secret contract functionality integrated to Enigma Blockchain, we will look into interoperability with Ethereum and the Cosmos ecosystem.

### Discussion:
https://forum.enigma.co/t/secret-contracts-on-enigma-blockchain/1284