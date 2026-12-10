# volume-loopback-over-socket

Two small Python experiments for measuring audio levels. The main one captures
whatever is playing through the Windows speakers (WASAPI loopback), reduces it
to a single volume number and publishes that over a ZeroMQ socket so another
machine can react to it. The second prints the pitch and volume of the
microphone.

## Volume Patch

`volume_patch/main.py` is the publisher and `volume_patch/listener.py` is an
example subscriber.

```mermaid
flowchart LR
    out[Default output device] -- WASAPI loopback --> main[volume_patch/main.py]
    main -- "ZeroMQ PUB/SUB, tcp port 5556" --> listener[volume_patch/listener.py]
```

- `main.py` finds the default output device on the WASAPI host API and opens
  it as a loopback input stream.
- Each block of samples is turned into one level value (average absolute
  amplitude, scaled) and published as a single character.
- `listener.py` subscribes to everything and prints the value it receives.

### Requirements

- Windows (WASAPI)
- A build of PyAudio with loopback support, i.e. one that accepts the
  `as_loopback` argument, such as
  [intxcc/pyaudio_portaudio](https://github.com/intxcc/pyaudio_portaudio).
  Stock PyAudio does not have it.
- `numpy`, `pyzmq`, `aiozmq`

### Running

The bind address in `main.py` and the connect address in `listener.py` are
hard-coded. Change both to the IP address of the machine running `main.py`
first, then:

```sh
python volume_patch/main.py      # on the Windows machine playing audio
python volume_patch/listener.py  # on the machine that wants the level
```

## Pitch Patch

`pitch_patch/main.py` reads the default microphone with unmodified PyAudio and
uses [aubio](https://aubio.org/) to print the detected pitch (Hz) and the
frame energy (volume) for every block.

> :warning: **This is incomplete.**

Requires `pyaudio`, `aubio` and `numpy`:

```sh
python pitch_patch/main.py
```

## Limitations

- The level is sent as one encoded character rather than a proper struct (a
  to-do noted in the code). Values above 127 encode to two bytes, which
  `listener.py` does not handle.
- If the default output device is not a WASAPI device the script falls back to
  another one without letting you choose.
- The pitch patch uses `numpy.fromstring` on binary data, which recent NumPy
  versions no longer support.
- There is no requirements file and neither patch has been tested recently.
