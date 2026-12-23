# Audio Console

A single-page tool for demoing and testing AA, SA and VT (Voice Translation) features. It plays an **agent** recording and a **customer** recording in parallel, so you can simulate a two-sided call without two people talking.

**Open it:** https://asivolenko.github.io/audio-console/audio-routing-console.html

Everything runs in your browser. Recordings are never uploaded, and there is nothing to install or build.

## Which tab to use

| | Krisp app | Extension mode |
|---|---|---|
| **Use it with** | The Krisp desktop app | The Krisp Chrome extension |
| **Agent recording** | Plays into VB-Cable, which acts as the agent's microphone | Handed to the extension as the page's microphone; not played out loud |
| **Customer recording** | Plays on the speaker you pick (Krisp Speaker by default) | Plays in the tab, like a remote caller |
| **Needs VB-Cable** | Yes | No |

Switching tabs stops whatever the tab you leave was playing.

## Requirements

- **Chrome or Edge.** The page needs to choose an output device per player, which other browsers may not support.
- **Microphone permission.** The browser asks when the page opens. The page needs it to read device names.
- **Krisp app tab:** the Krisp desktop app and [VB-Cable](https://vb-audio.com/Cable/). Restart the browser after installing VB-Cable.
- **Extension mode tab:** the Krisp Chrome extension, signed in to an account with Voice Translation. The page must be opened over `https://`, so use the link above rather than a local copy.

## Krisp app tab

1. In the Krisp app, select VB-Cable as the microphone: **CABLE Output** on Windows, **VB-Cable** on macOS.
2. Open the page and allow microphone access.
3. Check that the note under **Agent microphone** is green. If it is red, VB-Cable was not found.
4. Choose a recording for the agent, the customer, or both.
5. Press Play on one card, or **Play both**.

Options:

- **Ongoing call:** tick this when a call app is already using the Krisp microphone. When it is unticked, the page opens the Krisp microphone itself while the agent plays.
- **VT Delay:** waits 15 seconds before and after the recordings with the audio streams open, so you have time to turn Voice Translation on.
- **Playing on:** the line under each player shows the output device the browser is actually using.

The page always uses the standard VB-Cable pair. It ignores **CABLE In 16ch**, Cable A/B, VoiceMeeter and the browser's "Default" entries.

### Debug audio path

Use this section on the Agent card when the audio sounds wrong.

- **Record test** plays the agent recording once and records what arrives on the VB-Cable microphone and on the Krisp microphone. You can download both WAV files and a text report with sample rates, levels and clipped samples.
- **Playback** switches between the normal player and Web Audio with a larger buffer. Changing it reloads the page.

## Extension mode tab

1. Check that the first two items in the checklist are green: HTTPS, and extension active.
2. On this tab, click the Krisp icon or press **Alt+Shift+K**, pick the customer language and turn on **Voice Translation**.
3. Choose the agent and customer recordings.
4. Press **Play both**. The microphone status should read "processed by Krisp".

Good to know:

- **Ending the call:** the microphone closes 10 seconds after the recordings finish. **Stop both** closes it immediately.
- **VT Delay:** opens the microphone, waits 15 seconds before playing, and closes the microphone 15 seconds after the recordings end.
- **Hear agent output:** opens a small window that plays the agent audio as Krisp outputs it. It is a separate window because the extension treats all sound in the tab as the customer.

## Troubleshooting

| Problem | What to try |
|---|---|
| "VB-Cable is not installed" | Install it, restart the browser, then click **Rescan** |
| Device names are missing | Allow microphone access for the page, then click **Rescan** |
| You can hear the agent recording | Check **Playing on** under the Agent player; it should show VB-Cable |
| "NOT processed by Krisp" in Extension mode | Check that the extension is enabled and signed in, then reload the page |
| Agent audio is distorted | Run **Record test**. On Windows, also check that CABLE Input and CABLE Output use the same format in Sound settings |
| An update is not showing | Compare the **Last updated** badge at the top, and reload with Cmd+Shift+R (macOS) or Ctrl+Shift+R (Windows) |

## Development

The whole app is one file, [`audio-routing-console.html`](audio-routing-console.html): HTML, CSS and plain JavaScript, with no dependencies and no build step.

To work on it locally, serve the folder and open http://localhost:8000/audio-routing-console.html:

```bash
python3 -m http.server 8000
```

This is enough for the Krisp app tab. The extension only runs on `https://` pages, so test Extension mode on the published page.

GitHub Pages publishes every push to `main`, usually within a minute or two. Browsers may keep the old version for up to 10 minutes. Update the **Last updated** text near the top of the page with each change, so people can tell which version they have.
