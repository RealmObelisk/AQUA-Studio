<a id="top"></a>

![AQUA Studio — Parametric EQ for Windows](assets/cover.svg)

<h1 align="center">AQUA Studio</h1>

<p align="center">
  <strong>Compare two EQ curves and hear what changed.</strong>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#walkthrough">Walkthrough</a> ·
  <a href="#windows">Windows</a> ·
  <a href="#recipes">Recipes</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="release_note.md">Release notes</a>
</p>

> [!NOTE]
> **Unofficial project · v1.3.0 “Reference Pair”**  
> Installer and portable packages for Windows 10 and 11.
> The sample data below comes from the bundled example files.

## Why Studio?

A vocal preset sounds clearer, but it also sounds louder. Before keeping it, inspect the gain difference, match the listening levels by ear and check the same passage again.

**AQUA Studio** is an independent Windows fork of [h39s/AQUA](https://github.com/h39s/AQUA).
The original project provides system-wide parametric EQ controls through Equalizer APO, with AutoEQ presets and automatic preamp adjustment.

The Studio edition builds its workflow around **Reference pair**, **Delta curve** and **Device journal**.

| Project detail | Selection |
| --- | --- |
| Target | Windows 10 and 11 · x64 |
| Edition | Studio |
| Release | [v1.3.0 · Reference Pair](release_note.md) |
| Formats | Installer EXE · Portable ZIP |
| Source license | [GNU GPL v3.0 or later](https://github.com/h39s/AQUA/blob/main/LICENSE) |

<a id="highlights"></a>

## What the fork adds

![Reference pair · Delta curve · Device journal](assets/guide.svg)

### 01 · Reference pair

**Pin preset A while adjusting an independent copy in slot B.**

Use the same short passage and compare at similar perceived loudness.

> Save the trim used for the comparison separately from filter gain.

### 02 · Delta curve

**Plot the modeled response of B minus A over frequency.**

Place a cursor on a band to read the signed difference in decibels.

> A positive value means the modeled B response is higher at that frequency.

### 03 · Device journal

**Attach a listening note to an endpoint and a pair of presets.**

Record the passage, listening level and one observation per audition.

> Keep speaker notes separate from headphone notes even with identical filter settings.

---

<a id="walkthrough"></a>

## Walkthrough

### Desk headphones

The values and names in this example come from the bundled sample.

| Frequency | Preset A | Preset B | Review |
| --- | --- | --- | --- |
| 80 Hz | +2.0 dB | +1.0 dB | B reduces the modeled bass by 1 dB. |
| 500 Hz | 0.0 dB | 0.0 dB | The reference point stays level. |
| 3 kHz | +0.5 dB | +2.0 dB | B adds 1.5 dB here. |
| 10 kHz | −1.0 dB | −1.5 dB | B trims another half decibel. |

**What to check first**

Repeat the comparison with a second passage before replacing a favorite preset.

**Where the example stops**

The modeled response cannot predict the exact acoustic output at your ear.

### Try the sample

Open [reference-pair.csv](assets/reference-pair.csv) in a spreadsheet or text editor.
This UTF-8 file contains two example records.

```csv
hz,a_db,b_db,delta_db
80,2.0,1.0,-1.0
3000,0.5,2.0,1.5
```

---

<a id="windows"></a>

## Windows packages

**Built for Windows x64.** Download the asset that matches your setup.

| Package | Asset |
| --- | --- |
| Installer | `AQUA-Studio-1.3.0-win-x64-setup.exe` |
| Portable | `AQUA-Studio-1.3.0-win-x64-portable.zip` |

SHA-256 checksums for both assets are listed in `SHA256SUMS.txt`.

### Before your first session

- **Required** · Equalizer APO configured for the intended Windows playback device.
- **Preparation** · Keep a copy of the active configuration and start at a comfortable low volume.
- **First check** · Check the selected endpoint and confirm that the reference preset is active.

### Installer edition

Choose this for a regular setup on one PC.

1. Select the setup EXE for the version you intend to use.
2. Check the publisher and release source before opening the installer.
3. Choose the installation folder and follow the setup prompts.
4. Open **AQUA Studio** from the Start menu.
5. Review the first-session checklist above.

### Portable edition

Choose this for a self-contained copy of the application folder.

1. Select the portable ZIP for the same release.
2. Extract the entire archive into a writable folder.
3. Keep the bundled resources alongside `AQUA-Studio.exe`.
4. Open the application from the extracted directory.
5. Keep its local `Data` folder when moving the copy.

> [!TIP]
> Portable mode covers the application and its local preferences.
> External prerequisites and the files you work with remain separate.

### Where preferences belong

| Edition | Location |
| --- | --- |
| Installed | `%LOCALAPPDATA%\AQUA-Studio\` |
| Portable | `.\Data\` |
| Exported reports | A folder you choose when saving |

---

<a id="recipes"></a>

## Session recipes

### Make a reference

1. Choose the playback endpoint and save the current preset as A.
2. Duplicate it into B and change a single filter.
3. Review the combined response and preamp setting before listening.

### Audition a change

1. Loop a familiar passage at a comfortable low volume.
2. Alternate the two slots and adjust comparison trim to reduce loudness bias.
3. Write one observation before revealing the curve again.

### Move to speakers

1. Select the speaker endpoint and check Equalizer APO routing.
2. Start a new pair from the speaker reference.
3. Keep the headphone settings in their own journal entry.

### Keyboard shortcuts

| Shortcut | In the active workspace |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Switch A and B |
| <kbd>Ctrl</kbd> + <kbd>2</kbd> | Toggle the difference curve |
| <kbd>Ctrl</kbd> + <kbd>3</kbd> | Add a listening note |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | Export the current review |
| <kbd>Esc</kbd> | Dismiss the open preview |

These shortcuts work in the Windows interface.
They apply when the workspace has focus and the cursor is outside a text field.

## Troubleshooting

### No audible change

The chosen output may bypass the configured endpoint.

**Next step** · Check Windows playback routing and the Equalizer APO device setup.

### The curve shifts everywhere

A preamp or comparison trim changed.

**Next step** · Inspect the global gain values for both slots.

### The next switch sounds louder

Different spectra can affect perceived loudness.

**Next step** · Lower playback volume and match levels again before continuing.

<a id="faq"></a>

## Frequently asked questions

<details>
<summary><strong>Is the curve a microphone measurement?</strong></summary>

It models the configured filters. The acoustics of a room or headphone fit require a separate measurement.

</details>

<details>
<summary><strong>Does matching peak gain match loudness?</strong></summary>

No. Two curves with equal peaks can sound different in level. Use consistent material and a conservative volume.

</details>

<details>
<summary><strong>Does the portable build include Equalizer APO?</strong></summary>

The portable package covers the interface. The audio processing component still needs its own device configuration.

</details>

<details>
<summary><strong>Where can I find the original project?</strong></summary>

Visit [h39s/AQUA](https://github.com/h39s/AQUA).
The original authors maintain their own project and release schedule.

</details>

---

## Release checklist

The first Windows release is **Reference Pair**.
The following checks cover the release.

- [x] Check the selected endpoint and confirm that the reference preset is active.
- [x] Repeat the comparison with a second passage before replacing a favorite preset.
- [x] Compare the exported columns with [the example file](assets/reference-pair.csv).
- [x] Check the installer on a clean Windows x64 profile.
- [x] Verify that the portable copy finds its preferences after a folder move.

### Beyond v1.3.0

Plot multiple saved filter revisions against the same pinned reference.

## Feedback

Use the fork’s own issue tracker for edition-specific feedback.
Keep the report small enough for someone else to reproduce.

**Include these details**

Endpoint type, filter parameters, preamp values and the frequency where the two views disagree.

**Add the environment**

- Windows version and architecture
- AQUA Studio version and package type
- Steps leading up to the discrepancy
- Expected result and observed result

Review attachments for account names, personal paths and unrelated data before sharing.

## Credits and licensing

The starting point for this fork is [h39s/AQUA](https://github.com/h39s/AQUA).
Credit belongs to h39s and the upstream contributors for the original work.

**Upstream license** · [GNU GPL v3.0 or later](https://github.com/h39s/AQUA/blob/main/LICENSE)

Keep the original notices and license text with the fork. Provide the corresponding source for distributed builds under the applicable GPL terms.

AQUA Studio is an independent fork.
Its name and sample data do not imply endorsement by the upstream team.

---

<p align="center">
  <a href="#top">Back to top ↑</a> ·
  <a href="release_note.md">Release notes</a> ·
  <a href="https://github.com/h39s/AQUA">Original project ↗</a>
</p>
