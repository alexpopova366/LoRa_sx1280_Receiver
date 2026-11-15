<h1 align="center">LoRa SX1280 Receiver</h1>

<p align="center">
  <b>2.4 GHz LoRa receiver with an own SX1280 driver, on an STM32F446RE</b>
</p>

<p align="center">
  <img alt="C" src="https://img.shields.io/badge/C-STM32%20HAL-A8B9CC?logo=c&logoColor=white">
  <img alt="STM32F446RE" src="https://img.shields.io/badge/MCU-STM32F446RE-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="SX1280" src="https://img.shields.io/badge/Radio-SX1280%20LoRa%202.4%20GHz-1F6FEB">
</p>

## Overview

The receiving half of a LoRa link; the sending half is
[`LoRa_sx1280_Transmitter`](https://github.com/alexpopova366/LoRa_sx1280_Transmitter).
The SX1280 is driven directly over SPI with its command opcodes, written from the Semtech datasheet
instead of using Semtech's driver library.

## Radio settings

| Setting | Value |
|---|---|
| Frequency | about 2.400 GHz |
| Spreading factor | SF7 |
| Bandwidth | 400 kHz |
| Coding rate | 4/5 |
| Preamble | 12 symbols |
| Header | implicit, 8-byte payload, CRC on |

## Driver functions (`LoRa_Receive/Core/Src/main.c`)

| Step | Functions |
|---|---|
| Chip control | `ResetChip`, `SelectChip`, `SPI_WaitUntilReady` (BUSY line), `GetStatus` |
| Configuration | `SetStandby`, `setLoRaMode`, `setFrequency`, `setBufferBaseAddress`, `setModulationParams`, `setPacketParams`, `setDioIrqParams`, `setRxPeriod` |
| Reception | `ReadIrqStatus`, `GetRxBufferStatus`, `ReadReceivedData`, `GetPacketStatus` |
| Test | `RX_BitRateTest` |

Every SPI transfer can be logged over USART2 (`SPI_TransmitReceiveWithDebug`).

## Hardware

| Part | Connection |
|---|---|
| STM32F446RE (Nucleo) | host |
| SX1280 module, 3.3 V | SPI1 + NSS, BUSY, and RESET lines |
| Serial log | USART2 (ST-LINK virtual COM port) |

## Running it

Open `LoRa_Receive` in STM32CubeIDE, build, flash, and watch the received bytes in a serial terminal on
the ST-LINK port.

## Author

**Aleksandra Popova**, RWTH Aachen University.
