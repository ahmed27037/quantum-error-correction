# Quantum Error Correction Decoder

Real-time quantum error correction decoder with low-latency processing for Steane and surface codes.

## Overview

This project implements optimized quantum error correction decoders designed for FPGA implementation, featuring:
- Real-time decoding with low latency
- Support for Steane and surface codes
- Hardware-efficient implementations

## Features

- **Real-Time Decoding**: Low-latency decoders for Steane and surface codes
- **FlamingPy Alignment**: QEC implementation aligns with Xanadu's FlamingPy library interests
- **Hardware Efficiency**: Optimized for FPGA implementation with lookup tables and parallel processing
- **Feedback Loops**: Complete error correction cycle with latency measurements

## Installation

```bash
pip install -r requirements.txt
```

Or install as a package:

```bash
pip install -e .
```

## Quick Start

```python
from qec.decoder import SteaneDecoder
from qec.simulator import ErrorSimulator

decoder = SteaneDecoder()
simulator = ErrorSimulator(code_size=7)

# Simulate errors and correct
syndrome = simulator.measure_syndrome()
correction = decoder.decode(syndrome)
simulator.apply_correction(correction)
```

## Project Structure

```
.
├── qec/               # Quantum error correction
├── benchmarks/        # QEC performance benchmarks
└── examples/          # Surface code examples
```

## License

MIT License

