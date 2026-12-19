# etc-clients

A place to coordinate Ethereum Classic chain configurations.

| Network | Chain ID | Repository |
| --- | ---: | --- |
| Ethereum Classic mainnet | 61 | [mainnet](https://github.com/etc-clients/mainnet) |
| Mordor testnet | 63 | [mordor](https://github.com/etc-clients/mordor) |
| Devnets | 65xxxxxxx | [devnets](https://github.com/etc-clients/devnets) |

Specifications: [ECIPs](https://ecips.ethereumclassic.org) and the [Ethereum Classic execution specs](https://github.com/classix-dev/ethereum-classic-execution-specs).

## Ethereum Classic genesis file format

This text follows the format of an ECIP. It is not an ECIP: it has no number and has not been submitted to the [ECIP process](https://ecips.ethereumclassic.org).

| | |
| --- | --- |
| Title | Ethereum Classic genesis file format |
| Type | Informational |
| Status | Not submitted |
| Based on | [EIP-7949](https://eips.ethereum.org/EIPS/eip-7949) |
| License | CC0 1.0 Universal |

### Abstract

A JSON file that describes an Ethereum Classic network: its genesis block, its chain identifier and the block at which each fork activates. It is the genesis file of EIP-7949 with the forks of Ethereum Classic in `config`.

### Motivation

Each Ethereum Classic client reads its own genesis format, so a network other than mainnet and Mordor needs one configuration per client. With a single format, a network publishes one `genesis.json` that every client loads.

### Specification

A file in this format is a JSON object. A reader ignores the keys that this document does not define, at the top level and in `config`.

#### Top-level fields

Quantities are hexadecimal strings with the prefix `0x`. Data are hexadecimal strings with the prefix `0x` and an even number of digits.

| Field | Value | Default |
| --- | --- | --- |
| `config` | The object described below. | Required |
| `nonce` | Quantity, at most 8 bytes. | `0x0` |
| `timestamp` | Quantity. | `0x0` |
| `extraData` | Data, at most 32 bytes. | `0x` |
| `gasLimit` | Quantity. | Required |
| `difficulty` | Quantity. | Required |
| `mixhash` | Data, 32 bytes. | 32 zero bytes |
| `coinbase` | Data, 20 bytes. | 20 zero bytes |
| `alloc` | Object from address (data, 20 bytes) to account: `balance` (quantity), and optionally `nonce` (quantity), `code` (data) and `storage` (object from 32-byte data to 32-byte data). | Required |

#### `config`

| Key | Value | Default |
| --- | --- | --- |
| `chainId` | JSON integer. The chain identifier of EIP-155. | Required |
| `networkId` | JSON integer. The network identifier of the `eth` protocol. | `chainId` |
| `ecip1017EraRounds` | JSON integer. The length in blocks of an era of [ECIP-1017](https://ecips.ethereumclassic.org/ECIPs/ecip-1017). | 5,000,000 |
| fork keys | JSON integers, below. | Absent |

A file is in this format when its `config` has at least one of the fork keys below other than `homesteadBlock`, which is also a key of the go-ethereum format.

#### Fork keys

A fork key is the number of the first block of the fork. A fork whose key is absent never activates. Frontier has no key and is active from block 0. Two forks may share a block. What each fork changes is defined by its specification.

| Key | Fork | Specification | Mainnet | Mordor |
| --- | --- | --- | ---: | ---: |
| (none) | Frontier | | 0 | 0 |
| `homesteadBlock` | Homestead | [EIP-606](https://eips.ethereum.org/EIPS/eip-606) | 1,150,000 | 0 |
| `gasRepriceBlock` | Gas Reprice | [ECIP-1015](https://ecips.ethereumclassic.org/ECIPs/ecip-1015) | 2,500,000 | 0 |
| `dieHardBlock` | Die Hard | [ECIP-1010](https://ecips.ethereumclassic.org/ECIPs/ecip-1010), [EIP-155](https://eips.ethereum.org/EIPS/eip-155), [EIP-160](https://eips.ethereum.org/EIPS/eip-160) | 3,000,000 | 0 |
| `gothamBlock` | Gotham | [ECIP-1017](https://ecips.ethereumclassic.org/ECIPs/ecip-1017), [ECIP-1039](https://ecips.ethereumclassic.org/ECIPs/ecip-1039) | 5,000,000 | 0 |
| `defuseDifficultyBombBlock` | Defuse Difficulty Bomb | [ECIP-1041](https://ecips.ethereumclassic.org/ECIPs/ecip-1041) | 5,900,000 | 0 |
| `atlantisBlock` | Atlantis | [ECIP-1054](https://ecips.ethereumclassic.org/ECIPs/ecip-1054) | 8,772,000 | 0 |
| `aghartaBlock` | Agharta | [ECIP-1056](https://ecips.ethereumclassic.org/ECIPs/ecip-1056) | 9,573,000 | 301,243 |
| `phoenixBlock` | Phoenix | [ECIP-1088](https://ecips.ethereumclassic.org/ECIPs/ecip-1088) | 10,500,839 | 999,983 |
| `thanosBlock` | Thanos | [ECIP-1099](https://ecips.ethereumclassic.org/ECIPs/ecip-1099) | 11,700,000 | 2,520,000 |
| `magnetoBlock` | Magneto | [ECIP-1103](https://ecips.ethereumclassic.org/ECIPs/ecip-1103) | 13,189,133 | 3,985,893 |
| `mystiqueBlock` | Mystique | [ECIP-1104](https://ecips.ethereumclassic.org/ECIPs/ecip-1104) | 14,525,000 | 5,520,000 |
| `spiralBlock` | Spiral | [ECIP-1109](https://ecips.ethereumclassic.org/ECIPs/ecip-1109) | 19,250,000 | 9,957,000 |

ECIP-1010 and ECIP-1017 are written with the blocks of mainnet. In a file in this format, the pause block of ECIP-1010 is `dieHardBlock`, its continue block is `gothamBlock`, and the era length of ECIP-1017 is `ecip1017EraRounds`.

#### JSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$defs": {
    "hexUint": {
      "type": "string",
      "pattern": "^0x[0-9a-fA-F]+$"
    },
    "hexData": {
      "type": "string",
      "pattern": "^0x([0-9a-fA-F]{2})*$"
    },
    "address": {
      "type": "string",
      "pattern": "^0x[0-9a-fA-F]{40}$"
    },
    "hash": {
      "type": "string",
      "pattern": "^0x[0-9a-fA-F]{64}$"
    }
  },
  "title": "Ethereum Classic Genesis File",
  "type": "object",
  "required": [
    "config",
    "alloc",
    "gasLimit",
    "difficulty"
  ],
  "properties": {
    "config": {
      "type": "object",
      "required": [
        "chainId"
      ],
      "properties": {
        "chainId": {
          "type": "integer",
          "minimum": 1
        },
        "networkId": {
          "type": "integer"
        },
        "ecip1017EraRounds": {
          "type": "integer",
          "minimum": 1
        },
        "homesteadBlock": {
          "type": "integer"
        },
        "gasRepriceBlock": {
          "type": "integer"
        },
        "dieHardBlock": {
          "type": "integer"
        },
        "gothamBlock": {
          "type": "integer"
        },
        "defuseDifficultyBombBlock": {
          "type": "integer"
        },
        "atlantisBlock": {
          "type": "integer"
        },
        "aghartaBlock": {
          "type": "integer"
        },
        "phoenixBlock": {
          "type": "integer"
        },
        "thanosBlock": {
          "type": "integer"
        },
        "magnetoBlock": {
          "type": "integer"
        },
        "mystiqueBlock": {
          "type": "integer"
        },
        "spiralBlock": {
          "type": "integer"
        }
      },
      "additionalProperties": true
    },
    "nonce": {
      "$ref": "#/$defs/hexUint"
    },
    "timestamp": {
      "$ref": "#/$defs/hexUint"
    },
    "extraData": {
      "$ref": "#/$defs/hexData"
    },
    "gasLimit": {
      "$ref": "#/$defs/hexUint"
    },
    "difficulty": {
      "$ref": "#/$defs/hexUint"
    },
    "mixhash": {
      "$ref": "#/$defs/hash"
    },
    "coinbase": {
      "$ref": "#/$defs/address"
    },
    "alloc": {
      "type": "object",
      "patternProperties": {
        "^0x[0-9a-fA-F]{40}$": {
          "type": "object",
          "required": [
            "balance"
          ],
          "properties": {
            "balance": {
              "$ref": "#/$defs/hexUint"
            },
            "nonce": {
              "$ref": "#/$defs/hexUint"
            },
            "code": {
              "$ref": "#/$defs/hexData"
            },
            "storage": {
              "type": "object",
              "patternProperties": {
                "^0x[0-9a-fA-F]{64}$": {
                  "$ref": "#/$defs/hash"
                }
              },
              "additionalProperties": false
            }
          }
        }
      },
      "additionalProperties": false
    }
  },
  "additionalProperties": true
}
```

### Rationale

- **A key names a fork, not an EIP.** A network adopts the changes of a fork together. One key per fork keeps every network on a set of changes that a specification defines.
- **Unknown keys are ignored**, as in EIP-7949, so a file can carry keys that some readers do not know.

### Security Considerations

The format only describes the configuration of a network, and a node reads it only when its operator starts it with the file. It introduces no new security considerations.

### Copyright

CC0 1.0 Universal.
