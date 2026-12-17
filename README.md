# Dawn Cup

**What if you could pour a sunrise into your coffee?**

![A frame from the eight second Dawn Cup film](still.jpg)

[Watch the original eight second film](https://raw.githubusercontent.com/susanaef0903-source/dawn-cup-vibestudio/main/DawnCup.mp4) · [See the campaign experiment](https://github.com/susanaef0903-source/vibetube-ads)

## Creative brief

A tiny copper coffee pot wakes up and pours a sunrise into a teal mug in a New York kitchen. Golden steam forms a skyline and curls into a heart. The challenge was to tell a story without dialogue or titles.

## How I made it

I used Google’s VibeStudio workshop on Cloud Run. The ADK workflow drew on Memory Bank and retrieved fictional viewer feedback to develop four concepts. I chose the second concept for its tactile felt and knit textures. Veo rendered the clip with a single continuous shot as the goal.

I learned to separate the creative decision from the expensive rendering step. The workflow waits for a choice before asking Veo to generate a video. A finished render also needs a playback check.

## Try it locally

Download this repository and open index.html alongside DawnCup.mp4 and still.jpg. The player works offline. It does not call a paid API. The film illustrates one run and does not measure how consistently the model follows a prompt.

[Google codelab](https://codelabs.developers.google.com/codelabs/vibe-studio-lab/instructions) · [Original workshop source](https://github.com/gca-americas/vibetube-studio)

Sue Fernandez Rivera · DevFest 2026
