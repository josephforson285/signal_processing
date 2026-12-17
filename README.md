# Cleaning up a lion's roar with the Fourier transform

An **audio signal processing** project that uses a low-pass filter to reduce the high-frequency background noise in a lion recording, so the roar stands out.

![Raw and filtered waveforms](figures/raw_vs_filtered.png)

The roars keep most of their strength, while the background between them drops to almost nothing.

**Listen:** [original](data/07062015_lions_mono_short.wav) · [filtered](output/07062015_lions_mono_short_lowpass1500Hz.wav)

**Topics covered:** Fourier analysis, frequency spectra, low-pass filtering, and reading and writing WAV audio in Python.

## How it works

1. **Read** the mono recording: 20 seconds sampled at 44,100 Hz.
2. **Transform** it with a real fast Fourier transform (`np.fft.rfft`) to see which frequencies it contains.
3. **Filter** it by setting every frequency above 1,500 Hz to zero.
4. **Transform back** with the inverse (`np.fft.irfft`) and save the result as a new WAV file.

![Magnitude spectrum of the recording](figures/spectrum.png)

The spectrum guides the choice of cutoff. Most of the energy is at low frequencies, with the strongest peaks below about 600 Hz, so a 1,500 Hz cutoff keeps the main part of the roar. Some content above it is lost, including the smaller bump near 2,500 Hz. A lower cutoff removes more noise but makes the sound more muffled.

## Limitations

- Zeroing frequencies creates a very sharp cutoff, which can cause slight ringing around sudden sounds. A smoother filter, such as a Butterworth filter, would reduce this.
- Noise below 1,500 Hz stays in the recording because it overlaps with the roar.
- The improvement is shown through plots and audio, not with a measure such as signal-to-noise ratio.
