A Practice Lab tool is one HTML file. A JSON **manifest** identifies the tool. The rest of the file uses the **Practice SDK**, available as `lab` inside the player.

## Make a waltz click

Open the [Workshop](https://practicelabmusic.com/new), choose **Show code**, paste this entire example into **Tool file** and press **Run**. You don't need an AI request or a local build.

```html
<script type="application/lab-manifest">
{
  "id": "wiki-waltz-click",
  "version": 1,
  "sdkVersion": "0",
  "title": "Waltz Click",
  "description": "Count in three with an accent on the first beat.",
  "category": "Metronome",
  "permissions": []
}
</script>

<p>Count ONE, two, three. Step on ONE.</p>
<lab-tempo clock min="40" max="180" value="66"></lab-tempo>
<lab-play-button clock kind="play"></lab-play-button>

<script>
  lab.clock.setMeter(3, 4);
  lab.clock.onBeat(({ time, beat }) => {
    lab.sound.click(time, { accent: beat === 0 });
  });
</script>
```

Press **Play**. Count six beats. You should hear accents on beats **1** and **4** of that six-beat span. Change the tempo while it plays, then stop and restart. You should still hear a single pulse.

## Why it works

- Both controls have the `clock` attribute, so the tempo control and play button use the same clock.
- The beat index starts at zero in every bar. The first beat in 3/4 is `0`, followed by `1` and `2`.
- The callback supplies an audio time. Passing it to `lab.sound.click` keeps clicks scheduled even when the screen is busy.

**Try a variation.** Change the meter to `setMeter(4, 4)`, update the counting instruction and change the accent condition to `beat === 1 || beat === 3`. Press **Run** again. You now have a backbeat on two and four.

## Extend the tool

Use [the SDK reference](https://github.com/bgoonz/MusicLab/blob/main/packages/sdk/REFERENCE.md) for the available controls and permissions. A click needs no special permissions. For a listening exercise, declare the microphone permission and request input from a user action. Use the SDK for files, media and storage. The sandbox restricts direct network access.

For a larger example, read the [built-in metronome](https://github.com/bgoonz/MusicLab/blob/main/templates/standard-metronome.html). Look for the beat callback first, then follow how it handles subdivisions.

[Save or share your tool](https://github.com/bgoonz/MusicLab/wiki/Saving-and-sharing) · [Run the project locally](https://github.com/bgoonz/MusicLab/wiki/Development)
