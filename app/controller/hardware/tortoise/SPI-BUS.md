# Tortoise SPI bus

The driver uses separate SPI connections for output and input. Keep reads and
writes as separate operations: the SPI library/device setup requires distinct
connections and modes for the TX and RX lines.

```text
TX: host -> board 7 -> ... -> board 0
RX: host <- board 7 <- ... <- board 0
```

The Raspberry Pi driver opens `/dev/spidev0.1` for TX (mode 2) and
`/dev/spidev0.0` for RX (mode 0). Both use 1 kHz clock and 8 bits per word.
It writes on switch-machine state updates and polls RX every 250 ms.

## TX: motor and GPIO outputs

The output buffer holds 16 bytes: two TX bytes per board, for up to eight
boards. Each byte controls two switch-machine ports. The even-numbered ID uses
the high nibble and the odd-numbered ID uses the low nibble. Within each
nibble, bits 3-2 encode motor state and bits 1-0 encode GPIO0/GPIO1:

| Motor bits | Meaning |
| --- | --- |
| `00` | Idle |
| `01` | To position 0 |
| `10` | To position 1 |
| `11` | Brake |

Each state update changes only that port's bits in the retained TX buffer, then
sends the full buffer. TX reads are discarded.

## RX: position and presence

The input buffer holds 32 bytes: one RX byte per board, with four ports per
byte. The two-bit port fields are ordered as follows:

| RX byte bits | Port |
| --- | --- |
| 7-6 | 3 |
| 5-4 | 0 |
| 3-2 | 1 |
| 1-0 | 2 |

RX writes are filler bytes; the received bytes are compared with the previous
poll. A change reports a switch machine added, removed, or moved. `00` means
disconnected, `11` means connected with unknown position, and `01`/`10` encode
the position. Ports 0 and 3 interpret `01` as position 1 and `10` as position
0; ports 1 and 2 use the reverse mapping.
