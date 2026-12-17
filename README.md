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

## Running it

```bash
git clone https://github.com/josephforson285/signal_processing.git
cd signal_processing
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/lowpass_filter.ipynb
```

Run the notebook from the `notebooks/` folder, which Jupyter does by default, so that it can find the audio. To try another sound, change `infile_wav` (the chimpanzee recording is ready to use) and adjust `cutoff_hz` to suit its spectrum.

`scripts/stereo_to_mono.py` prepares new recordings: it averages the stereo channels into one and keeps the first 20 seconds. Set `infile_wav` at the top of the script and run it from the folder containing your file. The original stereo recordings are not included.

## Repository

```
├── notebooks/lowpass_filter.ipynb   the full analysis, with saved plots
├── scripts/stereo_to_mono.py        converts and shortens recordings
├── data/                            mono lion and chimpanzee recordings
├── output/                          filtered lion recording
├── figures/                         plots used in this README
└── requirements.txt
```
