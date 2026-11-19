Welcome to the Sumigoe user guide!

This documentation is organized in the format of FAQs. Please read "Getting Started" first if you are new, and read the following sections if you would like to learn more.

## Getting Started

### Who is Sumigoe for?

This app is designed for people who would like to modify the *perception* of their voice, especially on the gendered spectrum. It is designed with the trans (including transmasc, transfem) and nonbinary community in mind, but it can be useful for anyone with such needs.

It can be used as a tool to accompany self-practice using online resources, or it can be used under the guidance of a voice professional. As with all tools like this that can affect your health, consultation with a professional before using is recommended.

### What is the main feature of Sumigoe?

Sumigoe provides real-time *pitch* and *resonance* (formants) tracking and visualization. You can also record and play back your voice.

- **Pitch**: The fundamental frequency of your voice, produced by the vocal fold.
- **Resonance**: A quality that is produced by the vocal tract highlighting different frequencies in the sound spectrum. Usually described as bright/dark.
- **Formants**: A measurable set of frequencies that is highly linked to resonance. The "resonance" in Sumigoe is derived from formant measurements.

To learn more about those concepts, and their roles in the process of voice training, see the resources below:

- [Voice Resource Project](https://wiki.sumianvoice.com/wiki/pages/getting-started/)
- [Voice Map](https://map.sumianvoice.com/)

### How to use Sumigoe?

![Screenshot_20261119_093708.png](https://files.seeusercontent.com/2026/11/19/8yKv/Screenshot_20261119_093708.png)

First, make sure the device you are using is connected to a microphone and headphone/speaker. On desktop, the default sound input/output device should be set correctly.

After launching the app (and granting microphone permissions if prompted), click the central "Start record" button to start recording and analyzing your voice.

The "Formants" and "Pitch" plots will show real-time trajectories immediately after recording starts. After a few seconds, the main "Analysis" plot will be visible, which shows the combined pitch and resonance qualities of a past 3-second window in a 2D space. The central "dot" is the average pitch and resonance position, and the contour lines show the distribution of pitch and resonance in the 3-second window.

Click the "Finish" button to stop recording and see an overview. Then you can click the "Play" button to listen to the recording, or just start a new recording right away.

### Are my recordings private?

Yes. All processing happens locally, and data never leaves your device.

## Methodology

### How are the pitch and resonance values measured?

The approach of Sumigoe follows this paper: [On the Production and Perception of a Single Speaker's Gender](https://www.isca-archive.org/interspeech_2025/netzorg25_interspeech.html), which proposed measurements for the main perceived qualities of voice (Pitch, Resonance, Weight).

Pitch is predicted using an ML model called [CREPE](http://arxiv.org/abs/1802.06182). Formants are predicted using another ML model called [DeepFormants](https://pubs.aip.org/jasa/article/145/2/642/993741/Formant-estimation-and-tracking-A-deep-learning). As for the aggregated "Resonance" values, the formula in the Netzorg et al. paper is used, and the suggestion to use CREPE voicing region for resonance calculation is also used here.

Results from those existing research publications have validated that the ML-based approaches are the most accurate in detecting pitch and resonance.

### What about vocal weight?

According to Netzorg et al., a measurement for vocal weight that is meaningfully better than loudness remains unknown. It is very likely that vocal weight cannot be individually measured or individually controlled. Therefore, it's not included in Sumigoe.

### How does Sumigoe compare to other, more popular voice training apps?

Most other tools for voice training focus only on pitch, which is [insufficient](https://wiki.sumianvoice.com/wiki/pages/getting-started/pitch.html) for learning and may even have harmful consequences.

### Are there other existing tools that include real-time resonance feedback?

Very few, as far as I know.

A conference paper ([Web-Based Application for Real-Time Biofeedback of Vocal Resonance in Gender-Affirming Voice Training: Design and Usability Evaluation](https://www.isca-archive.org/interspeech_2025/mcallister25_interspeech.html)) has proposed a resonance feedback application, but it remains in a research environment and is not publicly available. Nonetheless, it has validated the potential benefits of such technology.

Sumigoe is inspired by its findings, and builds upon its idea by using more accurate ML-based methods, combining them with pitch and packaging it into a user-friendly app.

Another newer, commercial app includes resonance (formant) tracking as part of its feature set. However, it comes with significant shortcomings:

- It prominently features a "predicted gender" for the user's voice, which based on an unreliable and potentially biased ML model. The methodology is neither transparent nor validated in research. Not only does it put voice into a gendered binary, it is likely to cause serious harm for self-practicing users.
- It relies on cloud-deployed ML models and web-based technology for audio processing, which contributes to a laggy user experience and comes with privacy implications.

### Why doesn't Sumigoe display some kind of voice "gender"?

Human voice is diverse and expansive, while the perception of gender is affected by many factors (pitch, resonance, speech patterns, language and culture, etc.). Research (such as: [Towards an Interpretable Representation of Speaker Identity via Perceptual Voice Qualities](http://arxiv.org/abs/2310.02497), [Speech After Gender: A Trans-Feminine Perspective on Next Steps for Speech Science and Technology](http://arxiv.org/abs/2407.07235)) and evidence from the community have found that existing audio classification methods are insufficient to capture all the nuances of gender perception. In addition, in the context of voice therapy, learning to modify different components of the voice and forming personalized goals is critical, whereas following a black box "predicted gender" is not particularly informative.

## Trivia

### Who is the developer?

Sumigoe is developed by [Kei Tang](https://kei.sbeam.dev/), a trans person with voice therapy experience. It was developed during their time at [Recurse Center](https://www.recurse.com/), a programming retreat in NYC.

Open source contributions are always welcome.

### Why is it called Sumigoe?

It is a Japanese word that means "clear voice".

> [すみ‐ごえ‥ごゑ【澄声・清声】](https://kotobank.jp/word/%E6%BE%84%E3%81%BF%E5%A3%B0-2053879)
> 
> 〘 名詞 〙 すんだ声。濁りのない声。

## Known Issues and Limitations

- On lower-end devices (especially mobile), the processing speed of ML models is slower than real-time, which can cause the app to function incorrectly. On most modern devices it should not be a problem. Diagnosis: After enabling the "Debug" toggle, if you see `lat_P` larger than 95ms while recording, it's likely to cause issues.
- Properly signing the app requires time and money, especially on Apple systems. iOS is not planned for now, and other platform releases will likely come with installation warnings.
