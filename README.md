# Cynth

A command-line audio synthesizer written in C99 using only the standard library. It constructs the 44-byte RIFF/WAVE header manually and writes raw PCM audio samples directly to a `.wav` file on disk.

## Features

- Manual 44-byte RIFF/WAVE binary header generation
- Basic waveform synthesis (sine, square, sawtooth)
- Configurable sample rate, bit depth, frequency, and duration
- Zero external dependencies (C99 standard library only)

## Intention

I have started this application in order to teach myself how to code in c with no prior knowledge and no use of ai for code generation. All of the code is written by myself
using documentation I find online. As music is a passion of mine I will be turning this into a full vst plugin in the future but as of right now this is only to teach me
how to make a C program from scratch as I would like to become a systems engineer not just a full stack dev. If you are reading this thank you and please feel free to 
reach out to me if you want fix any of my mistakes, as Confucious says "Real knowledge is to know the extent of one's ignorance."

## Building

Requires a C99-compatible compiler (GCC or Clang) and CMake.

```bash
mkdir build
cd build
cmake ..
cmake --build .

