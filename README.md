# AM Stereo for SDR#

Experimental preview **0.1.2.0** for SDR# 1922 Beta, Windows x64 / .NET 10. This version decodes **Motorola C-QUAM** from live or recorded IQ. Version 0.1.2 adds a separate QUAM reception mode with cosine correction bypassed. NRSC-1 modified 75 µs de-emphasis and selectable 9/10 kHz tone notches remain available in both modes. **Kahn-Hazeltine independent sideband is planned and is not decoded by this version.**

## Install

1. Close the SDR# instance into which you are installing.

2. Extract the install ZIP into the folder containing `SDRSharp.exe`, preserving the `Plugins` directory. The DLL belongs at `Plugins\SDRSharp.AMStereo\SDRSharp.AMStereo.dll`.

3. Keep only one copy of this DLL in the SDR# installation. Backup DLLs must be outside its plugin scan locations.

4. Start SDR#, then open **Menu → Plugins → Audio : AM Stereo**. The panel and compact launcher identify version **0.1.2.0**.

The package includes only the plugin, documentation and validation report. SDR#, reference libraries, settings and recordings are not included. The source ZIP is for development and is not the installation package.

## Listen

Tune a known C-QUAM station and check **Enabled**. The decoder selects **RAW** mode and feeds decoded left/right audio into SDR#'s audio chain. It raises the RAW channel filter to 20 kHz if the previous width is smaller and the source permits it; you can adjust that filter afterward. Both sidebands must be retained. Narrower filters reduce available audio bandwidth and can impair stereo separation. Wider filters may admit more neighboring-channel interference.

- **Decoding: C-QUAM / QUAM (no correction)** selects the audio reconstruction. C-QUAM remains the default. QUAM uses the carrier-rotated synchronous I/Q signal for both sum and difference audio, without the inverse-cosine compatibility correction. It remains stereo; it is not the Mono control. Switching crossfades over a short interval and preserves carrier/pilot tracking and the existing audio-filter state.
- **Auto Stereo** uses the recovered 25 Hz pilot and carrier lock to engage stereo, blending toward mono when detection is lost.

- **Force Stereo** permits decoding without a detected pilot; carrier/phase protection still applies. It does not identify the transmission system or turn a mono broadcast into stereo.

- **NRSC-1 de-emphasis (modified 75 µs)** defaults on and corrects broadcast pre-emphasis before AAP. Uncheck it for a flat comparison or transmissions using different processing. The same correction is applied to both channels.

- **Tone Notch: Off / 9 kHz / 10 kHz** targets a narrow adjacent-channel carrier whistle. It defaults off. For the supplied WYLD recording, select **10 kHz**. The native notch has Q = 50; controls crossfade over a short interval rather than restarting the carrier decoder. The notch does not cancel an entire neighboring station's program audio. A notch at or above the audio Nyquist frequency is inactive and reported in the panel.

- **Mono** plays the recovered sum channel equally in both ears.

- **Stereo Width** adjusts how much difference-channel audio is mixed into the output. It is not a reception-confidence percentage.

- **Swap Left / Right** reverses the decoded channels.

- **Use compact Show/Hide panel** makes the docked panel a small launcher for the full controls. Its floating window's X hides it.

Disable AM Stereo to release its RAW demodulation flag and return to the preceding mode. A mode change you make yourself disables the decoder and preserves your newly chosen mode. If the plugin raised the RAW filter to 20 kHz, it restores the previous RAW width when disabling, provided you have not subsequently changed that width. It does not alter the native CCC or Neural NR enable controls.

The decoding mode, output, width, swap, de-emphasis, notch and window preferences survive a normal restart. The decoder deliberately starts **off** each time, so startup does not change the receiving mode. It may be enabled before starting reception. Another custom demodulator already using RAW audio must be disabled first. A stale/older SDR# without `UseRAWModeForDemod` cannot run this version.

## QUAM comparison and fading

QUAM is an alternate way of listening to C-QUAM transmissions. Removing the compatibility correction changes amplitude linearity and channel separation; distortion and leakage can be significant during strong asymmetric/single-channel modulation. It is not guaranteed to sound better, and it does not recover an independent Kahn-Hazeltine signal. Kahn-Hazeltine still requires its own decoder.

On a deliberately generated ordinary quadrature-AM signal, the QUAM path recovered the intended left/right tones. On generated C-QUAM it produced the expected uncorrected distortion. Native reference tests included 75% left-only modulation, balanced stereo, a centered mono signal with a separate nearby carrier, a time-varying delayed multipath signal, and switching modes during playback. All produced finite bounded output without steady managed DSP allocation. These are designed stress fixtures, not recordings of actual skywave propagation.

The fading/interference fixtures still showed stereo image rocking in both modes. Bypassing cosine correction alone does not fix carrier reference errors or selective fading in this implementation. The strong left-only fixture also exposed phase-reference bias in the existing carrier tracker, affecting C-QUAM as well as QUAM; improvement of that tracker remains outstanding. The clean balanced-tone test does not characterize that difficult case. Do not interpret this release as solved platform motion or AMAX certification. Actual shortwave C-QUAM IQ and expert references are still needed for field validation.

## Advanced Audio Processing companion

Use AAP **Listening Mode: Native audio**, centered **Pan**, and start with **MW — AM Stereo** or **MW — Full Sound**. The EQ and ordinary output controls remain available. AAP's audio quadrature and sum/difference presentations deliberately alter channel content; they are not C-QUAM decoding and should be left off when evaluating broadcast stereo.

Begin comparisons with **Audio Neural Noise Reduction off**. Its audio output may be mono and can remove stereo separation downstream. AM Stereo displays a notice if it detects the Audio Neural NR plugin enabled; it does not switch it off for you. Native AM CCC compatibility is outside this first version's scope, since decoding uses RAW.

The decoder retains 30 Hz high-pass filtering, a 25 Hz pilot notch and an audio low-pass at up to 10 kHz, limited by the actual output rate and source passband. The added NRSC stage follows the receiver transfer function in [NRSC-1-C 2024, section 6.2](https://www.nrscstandards.org/standards-and-guidelines/documents/standards/nrsc-1-c-2024.pdf): a pole at 2122 Hz and zero at 8700 Hz. This is the modified AM curve. Ordinary 75 µs FM de-emphasis has a different high-frequency response.

Native FFT synthesis, a Blackman-Harris window and native `ComplexFilter` implement the same real FIR on both stereo channels. The standalone stage was measured against the analytic NRSC magnitude and phase at the tabulated frequencies below the available audio Nyquist limit, at 16, 22.05, 32, 44.1, 48, 96 and 192 kHz. Maximum measured magnitude error was below 0.03 dB and phase error below 0.1 degree after removing its fixed delay. This is a measurement of the correction stage; the overall receiver response also includes the source/IF filter, decoder audio filters and any subsequent AAP EQ. It is not a certification of the complete receiver to NRSC-1.

The filter adds approximately 29 ms delay at 44.1 kHz (about 27 ms at 48 kHz); de-emphasis Off uses an equally delayed dry path to keep switching aligned. The native SDK provides no direct modified-NRSC filter design helper, so the standard's transfer function is used to synthesize its kernel with native FFT/window primitives; native DSP performs the convolution. No custom streaming sample ring or recursive audio filter is used.

## Validation and limitations

The unchanged release DLL was exercised inside an isolated native SDR# 1922 instance. C-QUAM reference IQ used independent left/right tones, a defined 25 Hz pilot, initial phase error and small positive/negative carrier offsets. Native decoder outputs were checked for separation, correct channel order, pilot-dependent mono fallback, Force Stereo, width, swap, finite output, silence and interruption handling. Generated references establish controlled behavior, not field reception quality or certification to a transmission standard.

Version 0.1.1 also checked the standalone de-emphasis/notch impulse responses, zero steady managed allocation, and inactive above-Nyquist notches. Native controls and an actual SDR# restart verified saved filter choices. Applying the new filters to exactly the same earlier WYLD PCM reduced integrated 9980–10020 Hz energy by approximately 41 dB with de-emphasis plus the 10 kHz notch; de-emphasis alone contributed about 10 dB. That comparison isolates the audio filters on previously decoded/AAP-processed PCM. The current release was separately exercised end to end with these filters before AAP.



The supplied 912 kS/s IQ recording centered on 1190 kHz was played through native Baseband File Player, tuned to **940 kHz**, with a **20 kHz** channel filter, RAW and the release decoder. The station was identified by the recording provider as WYLD. Its pilot and decoded audio were observed; the audio queue reported no underflows in the short test. This does not independently verify the broadcaster's original left/right program feed or quantify real-station separation. AAP's unchanged release was also exercised with its AM Stereo preset and Native listening mode.



This is an experimental listening preview. Advanced platform-motion protection modeled on later Motorola decoder chipsets has not been implemented in 0.1.2; the current carrier/phase protection and stereo blending are basic. Selective fading, overmodulation, mistuning, weak carriers and interference can cause distortion or stereo blending. Pilot detection is an engineering threshold with a hold interval, not a calibrated certainty score. No guarantee is made for every transmitter, receiver rate or noise condition. No physical radio was retuned or live station captured during these tests, and no long unattended run was performed. See `VALIDATION.json` for measurements and exact test scope.



## Decoder structure and next system



`IStereoDecoder` separates modulation-specific decoding from the SDR# input/output routing and panel. The narrower `IQuadratureStereoDecoder` interface adds cosine-correction control for this decoder family; the general interface remains unchanged for future systems. `CQUAMDecoder` uses native `Pll`, `Oscillator`, `IirFilter` and SDR# smoothing helpers. Carrier-relative envelope and phase recover sum/difference audio according to [BTS-1-1, sections 1.3, 3.4 and 3.7](https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/official-publications/standards/broadcasting-equipment-standards/broadcasting-specifications-and-standards-bts-bs/bts-1-1-am-broadcasting-stereophonic-operation). A protective phase limit prevents unbounded compatibility-correction gain near quadrature nulls.



The next decoder is Kahn-Hazeltine independent sideband. It will require its own documented reconstruction and tests, beginning with a confirmed 550 kHz IQ recording. It will not simply reinterpret the C-QUAM difference channel or label ordinary USB/LSB listening as a verified Kahn decoder. A system selector can be added when a second working decoder exists.



Channel IQ is resampled to the actual audio rate with native `IQResampler`, decoded inline, and passed through a native nonblocking `FloatFifoStream` to the `PreAF` hook. Both hooks run on the host DSP stream thread. The FIFO has an explicit one-second backlog bound and a short startup reserve; failure is shown and releases the owned host flag on the UI timer. Steady streaming work performs no file I/O and no managed allocation after warm-up. Buffers grow when necessary. Rate/tuning changes reset decoder state.



## Build



Place `AMStereo` and the accompanying `Shared` folder alongside the Airspy VDK `lib` folder. Install .NET 10 and provide SDR# according to the VDK instructions, then build with the target SDR# closed:



```powershell

dotnet build .\AMStereo\SDRSharp.AMStereo.csproj -c Release -p:SDRSharpDir="C:\Path\To\SDRSharp\"

```



SDK references are compile-time only. The project deploys its DLL under the target's `Plugins\SDRSharp.AMStereo` folder. No external NuGet dependency is required. Test-driver instrumentation is excluded from the source and install packages.



## License



See `LICENSE.txt` for the Airspy VDK license and its Airspy ecosystem restriction. Preserve the license notice when redistributing. C-QUAM is Motorola's system name; this preview is an independent software implementation and does not claim Motorola certification or endorsement.

