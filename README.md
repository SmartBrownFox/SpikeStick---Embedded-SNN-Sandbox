<div align="center">

# SpikeStick 
## The Embedded SNN Sandbox

A Spiking neural network (SNN) on a $15 wearable. Leaky integrate-and-fire (LIF) neurons running on the M5StickC Plus2 (ESP32).

I built this to prove that biologically-plausible computing doesn't need a GPU, using the analogy: All you need to prove something only a bucket, a faucet, a leak, and a quarter TSP of salt.

Platform Board Framework License: **BSD 3-Clause Status**

</div>

## What is this?

SpikeStick is a from-scratch, dependency-light spiking neural network (SNN) that runs on-device on an M5Stack StickC Plus2 which is a wearable ESP32 microcontroller the size of a thumb drive.

Instead of artificial neurons whcih are used in deep learning settings (continuous activations, matrix multiplies, GPUs), this project uses leaky integrate-and-fire (LIF) neurons which is the abstraction equivalent (equivalent being used loosely) computational neuroscientists use to model real biological neurons.

The information is carried by discrete spikes, not floats.

## The long game *(on what I plan to implemenet)*:

- LIF neurons firing in real time on the microcontroller

- IMU-driven input — the onboard 6-axis accelerometer/gyro feeds the network

- Cross-validation against Brian2 *(the same SNN simulated in Python)* on my laptop, in which the firmware results will be checked against its reference

- On-device learning spike-timing-dependent plasticity (STDP), "neurons that fire together, wire together" rule

- Gesture recognition, tap detection, activity classification. All of which inferences will be running locally, (no cloud, which means no telemetry either)

## The Actual Model *(My analogy)*: Leaky Buckets

**"Every neuron is essentially a bucket under a faucet."**

###  Concept | Bucket Analogy | In code

**Integrate** | Water drips ito the bucket | Incoming spikes add to `potential`

**Leak** | The bucket has a rack; water drains constantly | `potential` decays every tick

**Fire** |	Water reaches the rim, so the bucket tips and SPLASHES |	`potential ≥ threshold` → emit a spike

**Reset** | After tipping, the bucket is empty again |	`potential = 0`

**Weight** | How wide each faucet pipe is |	Connection strength `w`

**Time step** |	One iteration of the simulation clock |	One call to `step()`

**Learning** = adjusting how wide each pipe is. Everything else is "plumbing," so to speak.

## Hardware

### `` Component | Specs``

**SoC	ESP32-PICO-V3-02** | dual-core Xtensa LX6 @ 240 MHz

**Memory** |8 MB flash, 2 MB PSRAM, ~520 KB SRAM

**IMU** | MPU6886 — 6-axis (accel + gyro), I²C bus

**Display** | 1.14" TFT, 135×240 (ST7789v2)

**Audio** |	Passive buzzer (spike sonification!)

**Battery** | 200 mAh Li-Po (is able to run standalone without a power cable)

As you can see, nothing here needs a GPU, a cloud account, or a subscription. The neural network lives entirely on le chip.

## Getting Started

### Prerequisites

[VS Code](https://https://code.visualstudio.com/) or [VSCodium](https://vscodium.com/) (I use) with the [PlatformIO IDE extension](https://platformio.org/platformio-ide)

A USB-C **data cable** (**NOT** charge-only. The cable **NEEDS** to be capable of file transfer.)

The CP34X/CH9102 USB-serial driver ([M5Stack driver page](https://docs.m5stack.com/en/download))

### Build & Flash
```

git clone https://github.com/SmartBrownFox/SpikeStick---Embedded-SNN-Sandbox

cd SpikeStick

# Build
pio run

# Flash (replace COM port — on Windows check Device Manager, Linux: /dev/ttyUSB0 or /dev/ttyACM0)
pio run -t upload --upload-port COM5``

# Watch serial output
pio device monitor -b 115200
```

On first power-up from battery, the firmware holds GPIO4 high to keep the board alive, otherwise, without it, the stick browns out seconds after unplugging USB..*(Don't ask how I figured that one out...)*


## Repository Layout

```md
SpikeStick/
├── src/
│   ├── main.cpp          # firmware entry point
│   └── snn/              # the SNN core (see Roadmap)
├── include/              # headers
├── python/               # Brian2 cross-validation harness
├── docs/                 # design notes, math derivations
├── platformio.ini        # build configuration
└── LICENSE               # BSD 3-Clause
```

## Roadmap (M=Milestone)
- **M1 | Board bring-up:** serial, I²C scan, MPU6886 verification, IMU streaming
- **M2 | LIF neuron core:** the single neuron, integer/fixed-point math, me doing manual math for the docs tab
- **M3 | Spike encoding:** IMU signal → spike train (rate coding)
- **M4 | Network:** small LIF population, raster plot on the TFT display
- **M5 | Sonification:** buzzer mirrors spike activity (getting to hear your neurons!)
- **M6 |  Brian2 cross-validation:** firmware vs. reference simulator, side-by-side
- **M7 |  STDP learning:** synapses that strengthen/weaken based on spike timing
- **M8 |  First real task:** gesture classification, fully on-device

## The Cross-Validation Principle
A neural network you can't verify would be a neural network you're just hoping works. I will run each milestone to be checked against Brian2.

Brian2 is an established, peer-reviewed Python SNN simulator and it runs on the identical math.

If any of the "buckets" leak differently in C++ than in Python, would prefer to find out before trusting the hardware.

> Most of Python's tooling is free and open-source, as I want everything in this project to be!

## Want to Learn the Neuroscience Behind This Project?
- [Neuronal Dynamics](https://neuronaldynamics.epfl.ch/) | Wulfram Gerstner's free EPFL textbook | Chapter 1 covers the LIF model this project implements

- [Principles of Neural Science](https://archive.org/details/principlesofneur00kan) | Kandel et al. | I consider it "the bible of my neuroscience & biology" studies, above is the Internet Archive link for it

- [Brian2 documentation & tutorials](https://brian2.readthedocs.io/) — build the same neuron in Python in an afternoon

## Contributing
Issues, ideas, and pull requests are all welcome. Especially from anyone experimenting with SNNs! I'm interested a lot in computational neuroscience, so if you build something with SpikeStick, I genuinely want to hear about it!!

## Re-going Over License, Gotta Make Sure

BSD 3-Clause. Free to use, copy, modify, and redistribute, in source or binary form. Two conditions and one protection:

Keep the copyright notice (Wesley Charlton's) in redistributions of source code.

Repeat the notice in documentation/materials shipped with binary distributions.

Names may not be used for endorsement, you can fork and use SpikeStick, but you can't advertise a product with "SpikeStick" or the author's name implying official backing.

That's the whole deal. Fork it, learn from it, build on it — just leave the credit line standing.

<div align="center">

## Built by Wesley Charlton

> "No clouds. No subscriptions. Just spikes." ~Charlton, 2026

</div>