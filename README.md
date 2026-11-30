# softmodem

**Your sound card is a modem. It just doesn't know it yet.**

![Language](https://img.shields.io/badge/language-C%2B%2B20-blue)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
![License](https://img.shields.io/badge/license-MPL--2.0-green)
![Bell 103](https://img.shields.io/badge/Bell%20103-300%20bps-orange)

**softmodem** is an open-source C++ library that enables bidirectional digital communication over ordinary audio interfaces. It implements traditional modem technology entirely in software, allowing applications to transmit and receive arbitrary streams of bytes using commodity audio hardware.

Using a compact, protocol-independent API, applications can communicate over direct audio connections, acoustic couplers, virtual audio devices, and other audio channels capable of faithfully carrying modem signals.

## Features

- **Software-defined modulation and demodulation**; modem signaling is implemented entirely in software
- **Full-duplex communication**; transmit and receive data simultaneously
- **Bell 103 support**; traditional 300 bps frequency-shift keying (FSK)
- **Binary-transparent communication**; send arbitrary byte streams, not just text
- **Automatic carrier detection**; determine whether a remote modem is present
- **Originate and answer modes**; complementary signaling roles for communication between endpoints
- **Simple C++ API**; create, start, send, receive, and stop a modem without dealing directly with audio processing
- **Buffered I/O**; separates application-level byte transfers from real-time audio processing
- **Application-defined receive blocks**; a callback interface designed to accommodate variable-length messages, command sequences, and application-specific protocols
- **Extensible architecture**; additional modem standards can be implemented behind the same application-facing interface
- **Integrated audio support**; built using the excellent [miniaudio](https://miniaud.io/) library
- **Sample application**; includes `softerm`, a terminal application demonstrating library integration

## Why softmodem?

There are countless ways to communicate between computers today, but most require a shared network, compatible digital interfaces, or specialized hardware. Audio is different; nearly every modern computing device can produce or capture it.

That's the sanitized version of the story...

The story of softmodem is actually a very sentimental tale. It began when my oldest friend, whom I met in the early 1990's and bonded with over our love of computers and calling BBS's (Bulletin Board Systems), remembered the telephone number for an old system - Spaceborn II in the 407 area code - and dialed it. It picked up! Neither of us have a computer with a modem. Neither of us have a land line. But, we both wanted to know what was on the other end... what's still there?

So the brainstorming began. What <i>do</i> we have? Computers. Sound cards. Cell phones with 3.5mm headset jacks. Maybe there's something there...

I experimented with breadboarding a custom, double-headed TRRS cable that could swap the lines on the other end... that is, microphones tied to output lines... and ended up with a much dumber solution... and more heartbreak, since cell devices seem to squelch sine waves around the 1KHz range. Consequently, we still don't know what's picking up. We don't know what remains of Spaceborn. Maybe we'll find out some day.

![First prototype - my phone did not recognize it as a headset, no matter what I tried](images/softmodem_cable_bbproto.jpg)
![Second prototype - my really dumb acoustic coupling with earbuds](images/softmodem_cable_acproto.jpg)

Still, softmodem was a great learning opportunity and got me interested in writing audio software - and that led to the development of Possum, my DAW.

## Currently supported modem standard(s)

| Standard | Modulation | Bit rate | Framing | Duplex |
|---|---|---|---|---|
| Bell 103 | FSK | 300 bps | 8N1 | Full |

The public interface is designed to accommodate additional modem standards without requiring applications to implement standard-specific signal processing.

## How it works

At the application level, softmodem behaves much like a conventional byte-oriented communications interface.

```text
         Computer A                     Computer B

        Application                    Application
             ↕                              ↕
       softmodem (Originate)          softmodem (Answer)
             ↕                              ↕
        Audio device                   Audio device
             ↕                              ↕
             └────── Audio channel ─────────┘
```

Internally, outgoing bytes are serialized into framed bits and converted into audio waveforms. Incoming audio is analyzed to identify signaling frequencies, recover bit timing, validate framing, and reconstruct the original bytes.

The Bell 103 implementation uses:

- Sine-wave FSK modulation
- Sliding-window frequency analysis
- Carrier detection and tone discrimination
- Sample-driven bit timing
- Start- and stop-bit validation
- Independent transmit and receive buffers
- 48 kHz floating-point mono audio processing

All of this is handled by the library, leaving the application free to concentrate on what the transmitted data actually means.

## Getting started

It's important to note up-front that softmodem was written for Windows but, that being said, should be pretty portable.
You'll need VS2026 or the MSVC v145 platform tools.

Clone the repository:

```sh
git clone https://github.com/keelanstuart/softmodem.git
```

Open `softmodem.slnx` in Visual Studio and build the solution.

The supplied solution contains both the softmodem dynamic library and the softerm sample application.

miniaudio is included in the source tree so there are no external dependencies you need to worry about configuring.

### Integrating softmodem

1. Add the repository's `Include` directory to your project's include paths.
2. Link against the generated softmodem import library matching your application's architecture and configuration.
3. Make the corresponding softmodem DLL available to your application.
4. Include `softmodem.h`.

That's it. Your application can now communicate through audio.

## Example

The following example creates a Bell 103 modem, starts it in originate mode, waits for a remote carrier, and exchanges data.

```cpp
#include <softmodem.h>
#include <chrono>
#include <thread>
#include <cstdio>

int main()
{
    auto* modem = IModem::Create(IModem::Bell103);

    if (!modem)
        return 1;

    // originate mode is like you're dialing out... "ATDT", if you will
    if (!modem->Start(IModem::Originate))
    {
        modem->Release();
        return 1;
    }

    // Wait up to 30 seconds for the remote modem.
    auto deadline = std::chrono::steady_clock::now() + std::chrono::seconds(30);

    while (!modem->Online())
    {
        if (std::chrono::steady_clock::now() >= deadline)
        {
            modem->Release();
            return 1;
        }

        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }

    uint8_t buffer[256];
    while (modem->Online())
    {
        size_t received = modem->Receive(buffer, sizeof(buffer), sizeof(buffer));

        if (received)
            std::fwrite(buffer, 1, received, stdout);
        else
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }

    modem->Stop();
    modem->Release();

    return 0;
}
```

The modem at the opposite end should be started in `IModem::Answer` mode.

## API overview

The entire public interface is exposed through `IModem`, defined in [softmodem.h](Include/softmodem.h).

| Method | Purpose |
|---|---|
| `Create()` | Creates a modem using the specified standard and audio device preferences |
| `Start()` | Starts modem operation in the specified role |
| `Online()` | Reports whether a remote carrier is detected |
| `Send()` | Submits a buffer of bytes for transmission |
| `Receive()` | Retrieves received bytes, optionally using a block-processing callback |
| `Stop()` | Stops modem operation |
| `Release()` | Stops operation and releases the modem's resources |

### Receive-block processing

The receive interface includes an optional `ReceiveBlockFunc` callback, which was aimed at making terminal escape sequences (ANSI, VT-100, etc) easier to handle, could be used for transfer protocols, etc.

The callback interface provides three possible responses:

| Response | Meaning |
|---|---|
| `ContinueBlock` | Continue collecting bytes |
| `EndBlock` | Complete the current receive operation |
| `DiscardBlock` | Discard the current block |

## softerm

The repository includes [softerm](Samples/softerm), a sample terminal application built on top of softmodem.

It demonstrates how modem functionality can be integrated into a conventional application without requiring the application to implement its own modulation, demodulation, or audio processing.

It also provides a starting point for experimenting with communication between two softmodem instances.

## Connecting

The simplest hardware arrangement consists of two computers with audio input and output capabilities:

Connect each computer's audio output to the other computer's audio input (easier said than done?) and adjust levels accordingly. Potential connection methods include acoustic coupling using speakers and microphones, or virtual audio routing between applications on the same computer.

Start one modem in originate mode and the other in answer mode.

## A note about audio channels

Not all audio channels are created equal.

Modern voice communications systems frequently apply noise suppression, echo cancellation, automatic gain control, and speech-oriented compression. These technologies can significantly distort or even completely remove modem signaling tones.

For best results:

- Disable audio enhancements and noise suppression where possible
- Avoid clipping and excessive signal levels
- Prefer unprocessed audio paths
- Use direct audio connections when practical
- Verify that both endpoints are using complementary modem roles

Compatibility with particular telephone networks, voice-over-IP services, or wireless communications systems depends on the characteristics of their audio paths. It's messy out there, folks.

## Project status and future directions

softmodem currently implements only Bell 103, because I assumed it would be the most tolerated over noisy cellular connectionsm, but it is also intended as a foundation for further experimentation with software-defined modem technology.

Potential future directions include:

- Additional modem standards
- Higher bit rates and alternative modulation techniques
- Additional platform support
- Improved carrier detection and signal recovery
- Signal diagnostics and visualization tools
- More communications applications and examples
- Open comms using frequncy ranges that only dogs can hear

The goal is to keep modem-specific complexity inside the library while maintaining a small, straightforward application interface.

## Contributing

Contributions, experiments, bug reports, and discussion are welcome.

If you've used softmodem to communicate with unusual hardware, vintage computers, or over an unconventional audio channel, I'd love to hear about it!

## License

softmodem is distributed under the [Mozilla Public License 2.0](LICENSE). The miniaudio license is public domain / MIT-0.

softmodem is Copyright © 2026 Keelan Stuart.

---

*Sometimes the most interesting way to move data between two computers is to make them talk to each other. Literally.*
