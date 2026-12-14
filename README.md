# FundMe - Blockchain Bootcamp Project

FundMe is a Solidity smart contract that accepts ETH contributions, records the total amount contributed by each address, and allows only the contract owner to withdraw the collected funds.

## Contract Flow

```mermaid
flowchart TD
    A([Contributor]) -->|Sends ETH| B[FundMe.fund]
    B --> C[PriceConverter]
    C -->|Reads latest ETH/USD price| D[Chainlink Price Feed]
    D --> E{Contribution worth at least 5 USD?}
    E -->|No| F[Transaction reverts]
    E -->|Yes| G[(Contribution recorded by address)]
    G --> H[(ETH stored in FundMe)]
    I([Contract Owner]) -->|Calls withdraw| J{onlyOwner check}
    J -->|Not owner| K[Transaction reverts]
    J -->|Owner| L[Reset contribution records]
    L --> M[Transfer full balance to owner]
    H --> M
```

## Assignment Requirements

| Requirement | Implementation |
| --- | --- |
| Accept ETH contributions | The payable `fund()` function accepts ETH. The `receive()` and `fallback()` functions also forward direct ETH transfers to `fund()`. |
| Record each address's contribution | `addressToAmountFunded` stores the total ETH contributed by each address. |
| Only the owner can withdraw | The `onlyOwner` modifier protects the `withdraw()` function. |

## How the Contract Works

1. The account that deploys `FundMe` becomes the owner.
2. A user sends ETH through `fund()` or directly to the contract.
3. `PriceConverter` reads the ETH/USD price from a Chainlink price feed.
4. The contribution must be worth at least `5 USD`.
5. The contract adds the contributed ETH to the sender's recorded total.
6. Only the owner can call `withdraw()`.
7. On withdrawal, contribution records are reset and the full contract balance is sent to the owner.

## Project Structure

| File or folder | Purpose |
| --- | --- |
| `FundMe.sol` | Main smart contract. It accepts contributions, records funders and contributed amounts, stores the owner, and implements owner-only withdrawal. |
| `PriceConverter.sol` | Solidity library that reads the Chainlink ETH/USD price and converts an ETH amount into its USD value. |
| `.deps/` | Locally resolved Chainlink dependency files used by Remix. It contains the `AggregatorV3Interface` contract interface and dependency metadata. |
| `.states/` | Saved Remix virtual-machine state for the Osaka and Shanghai EVM environments. |
| `artifacts/` | Generated compilation output, including the contract ABI, bytecode, metadata, and compiler build information. |
| `.prettierrc.json` | Formatting rules used for Solidity and other project files. |
| `remix.config.json` | Remix project configuration, permissions, validation rules, supported networks, and enabled features. |

## Main Contract Components

### `FundMe.sol`

- `addressToAmountFunded`: Maps each contributor address to its total ETH contribution.
- `funders`: Stores the addresses that have funded the contract.
- `i_owner`: Stores the address that deployed the contract.
- `MINIMUM_USD`: Sets the minimum contribution value to 5 USD with 18-decimal precision.
- `fund()`: Accepts ETH, checks its USD value, and records the contribution.
- `onlyOwner`: Rejects withdrawal attempts from any address other than the owner.
- `withdraw()`: Resets contribution records and transfers the complete balance to the owner.
- `receive()` and `fallback()`: Route direct ETH transfers through `fund()`.

### `PriceConverter.sol`

- `getPrice()`: Reads the latest ETH/USD price from the Chainlink price feed.
- `getConversionRate()`: Converts a supplied ETH amount from wei into an 18-decimal USD value.

## Chainlink Price Feed

The project uses the Sepolia ETH/USD Chainlink price-feed address:

```text
0x694AA1769357215DE4FAC081bf1f309aDC325306
```

Because this address is hard-coded, the funding flow is designed for the Sepolia network. A different network requires the correct ETH/USD price-feed address for that network.

## Using the Project in Remix

1. Open the project in Remix.
2. Compile `FundMe.sol` with Solidity `0.8.18` or a compatible `0.8.x` compiler.
3. Connect Remix to Sepolia and deploy `FundMe`.
4. Call `fund()` with enough ETH to meet the 5 USD minimum.
5. Read `addressToAmountFunded` with a contributor's address to verify the recorded amount.
6. Call `withdraw()` from the deploying account.
7. A withdrawal attempt from another account will revert with `NotOwner`.

## License

This project is licensed under the MIT License, as declared in the Solidity source files.
