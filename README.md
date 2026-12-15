
<p align="center">
  <img src="TypeBloom-OG.webp" alt="TypeBloom — Make your words come alive" width="100%">
</p>

Creative typography tools for DaVinci Resolve.

**Multiple fonts. Multiple styles. One layer.**

Turn ordinary subtitles into expressive, animated typography. Highlight individual words, experiment with fonts, colours and movement, and bring your message to life — all within the same layer, directly from the Edit Page.

Less complexity, more creativity.

**[Download TypeBloom 2.0 — Free](https://www.lenakonstantinidi.com/typebloom)**

---

## See TypeBloom in action

<p align="center">
  <a href="https://youtu.be/HU1DKiHpPLM">
    <img src="https://i.ytimg.com/vi/HU1DKiHpPLM/hqdefault.jpg" alt="Watch the TypeBloom presentation video" width="700">
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/HU1DKiHpPLM">▶ Watch the presentation on YouTube</a>
</p>


## Before & After

<table>
  <tr>
    <th width="50%">Before — Multiple Text+ layers</th>
    <th width="50%">After — A single TypeBloom title layer</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="Screenshots/typebloom-before.png" alt="Multiple Text+ layers in DaVinci Resolve" width="100%">
    </td>
    <td valign="top">
      <img src="Screenshots/typebloom-after.png" alt="A single TypeBloom title layer" width="100%">
    </td>
  </tr>
</table>

---

## TypeBloom Studio 1.0

### Creative typography. Expressive motion.

Create expressive, animated titles without building complex Fusion compositions from scratch.

- Dynamic word styling
- Individual fonts, styles, sizes and colours
- Individual word positioning
- Global and selective glow with independent softness controls
- Native outline and drop shadow
- Independently animatable Drop Shadow Opacity
- Native Write On and character-by-character Follower animations
- Synchronised character fades across text, outline, shadow and glow
- Native keyframe and curve editing
- Creative control directly from the Edit Page

All within a single native Text+ title clip.

<table>
  <tr>
    <th>Text</th>
    <th>Groups</th>
    <th>Animation</th>
  </tr>
  <tr>
    <td valign="top"><img src="Screenshots/typebloom-studio-text.png" alt="TypeBloom Studio Text Inspector" width="280"></td>
    <td valign="top"><img src="Screenshots/typebloom-studio-groups.png" alt="TypeBloom Studio Groups Inspector" width="280"></td>
    <td valign="top"><img src="Screenshots/typebloom-studio-animation.png" alt="TypeBloom Studio Animation Inspector" width="280"></td>
  </tr>
</table>

## TypeBloom Convert 2.0

### From subtitles to creative typography.

Transform your existing subtitles into fully editable TypeBloom titles, ready to style and animate.

Create titles using the default TypeBloom Studio template or your own personalised TypeBloom presets.

- Convert selected subtitles or an entire subtitle track
- Choose between the default TypeBloom Studio title and your own compatible TypeBloom presets
- Reuse personalised titles from the Media Pool or Power Bins
- Preserve original text, timing, duration and line breaks
- Keep your original subtitle track intact
- Create independent, editable TypeBloom titles
- No AI subscription required

<p align="center">
  <img src="Screenshots/typebloom-Convert.png" alt="TypeBloom Convert 2.0 in a DaVinci Resolve editing project" width="800">
</p>

---

## Download

The complete TypeBloom 2.0 package includes:

- TypeBloom Studio 1.0
- TypeBloom Convert 2.0
- Installation instructions
- License terms

**[Download TypeBloom 2.0 from the official website](https://www.lenakonstantinidi.com/typebloom)**

**[Download the TypeBloom User Guide (PDF)](TypeBloom_User_Guide_2.0.pdf)**

## Installation

### TypeBloom Studio

1. Extract the downloaded ZIP file.
2. Double-click `TypeBloom Studio.drfx`.
3. Confirm the installation.
4. Find TypeBloom Studio in Effects Library → Titles.

### TypeBloom Convert

Close DaVinci Resolve and copy both files:

- `TypeBloom Convert.lua`
- `TypeBloom_Convert_Core.txt`

**macOS**

`~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Scripts/Utility/`

**Windows**

`%APPDATA%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Scripts\Utility\`

Create the Utility folder if necessary.

Keep both files together and ensure that only one version of each tool is installed.

Restart DaVinci Resolve.

Launch TypeBloom Convert from Workspace → Scripts → TypeBloom Convert.

---

## Quick Start Guide

### Video tutorial

Watch the video tutorial for a complete step-by-step demonstration of TypeBloom Convert and TypeBloom Studio.

<p align="center">
  <a href="https://youtu.be/2bqfIZr_YQY">
    <img src="https://i.ytimg.com/vi/2bqfIZr_YQY/hqdefault.jpg" alt="TypeBloom for DaVinci Resolve — Step-by-step video tutorial" width="700">
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/2bqfIZr_YQY">▶ Watch the full tutorial on YouTube</a>
</p>

### 1. TypeBloom Convert

1. Create or import your subtitles into your timeline.
2. Launch TypeBloom Convert from Workspace → Scripts → TypeBloom Convert.
3. Choose **Selected subtitles** or **All subtitles from track**.
4. Under **Title Source**, choose **Default TypeBloom Studio** or **Selected Media Pool Title**.
5. Choose **Create new Video Track** or **Use existing Video Track**.
6. Check the number of subtitles to convert.
7. Click **Convert to TypeBloom**.

Your converted titles preserve the original subtitle text, timing, duration and line breaks. They are marked in purple when supported by DaVinci Resolve.

Your original subtitle track remains intact.

### 2. Create and reuse your own TypeBloom presets

Create personalised TypeBloom titles and reuse them across your projects.

<p align="center">
  <img src="Screenshots/typebloom-convert-title-source.png" alt="TypeBloom Convert Title Source options" width="380">
</p>

1. Add a TypeBloom Studio title to your timeline.
2. Customise the typography, styling, animations and effects according to your preferences.
3. Give your title a descriptive name using Inspector → File → Clip Name.
4. Drag the customised title from your timeline into the Media Pool or a Power Bin.
5. Select your saved title in the Media Pool.
6. Launch TypeBloom Convert.
7. Under **Title Source**, choose **Selected Media Pool Title**.
8. Verify that the name of your selected preset appears below the Title Source menu.
9. Convert your subtitles.

Each converted subtitle becomes an independent, editable TypeBloom title based on your selected preset.

Power Bins allow you to reuse your personal TypeBloom presets across projects within the same Project Library.

**Note:** Selected Media Pool Title is designed for compatible TypeBloom Studio presets. Arbitrary third-party Fusion titles are not currently supported.

### 3. TypeBloom Studio

Select a converted TypeBloom title or add a new TypeBloom Studio title from the Effects Library.

Open the Inspector to access three dedicated creative tabs:

**Text**

Customise your text, typography, alignment, positioning and global effects.

Adjust Global Glow, Outline and Drop Shadow directly from the Inspector.

**Use Apply Styling to reapply your Word Group styling after editing the text.**

> **Important — Styled Text keyframe**
>
> The red keyframe diamond next to the Text field is part of TypeBloom Studio's Word Groups functionality.
>
> Do not deactivate it, as this will prevent Word Groups from working correctly. Reactivating the keyframe does not restore the original functionality.
>
> If you accidentally deactivate it, use Undo immediately.

**Groups**

Create and manage Word Groups by entering the numbers of the words you wish to style in the Word Numbers field.

Each group can have its own font, style, colour, relative size, horizontal and vertical positioning, and independent Glow settings, including colour, intensity and softness.

Use Add Group, Remove Group and Active Group to manage your different styles.

If you add, remove or rearrange words, check the Word Numbers assigned to each group.

**Glow settings**

Global Glow and Word Group Glow have independent settings.

Glow Intensity ranges from 0 to 1. Both Glow Intensity and Glow Softness start at 0.

To create a visible Glow effect, enable Glow and increase both Glow Intensity and Glow Softness.

**Animation**

Bring your typography to life with native Write On and character-by-character Follower animations.

Customise the character range, animation order, delay, opacity, character offset, shear, size, softness and glow.

Character opacity animations synchronise the appearance of text, outline, shadow and glow.

Global Glow Softness and Drop Shadow Opacity can also be animated independently.

Fine-tune your animations using DaVinci Resolve's native keyframe and curve editors.

**All within a single title layer, directly from the Edit Page.**

For more detailed instructions, consult the [TypeBloom User Guide (PDF)](TypeBloom_User_Guide_2.0.pdf).

---

## Compatibility

TypeBloom Studio 1.0 and TypeBloom Convert 2.0 have been tested together in DaVinci Resolve Studio 21.2.1 on macOS (Apple Silicon).

Compatibility with other operating systems, other Resolve versions and the free edition of DaVinci Resolve has not yet been verified.

## Known Limitations

### Undo / Redo

Undo/Redo may not reliably restore Word Group styling changes. This behaviour has been reproduced by Blackmagic Design Support and reported to their Product Management team. A resolution has not yet been confirmed.

### Follower Inspector Display

Follower animation values may occasionally fluctuate in the Edit Inspector during render cache processing, without affecting the actual animation or visual output in my tests.

Blackmagic Design Support has reproduced this behaviour, considers it unexpected, and is investigating it further with its Product Management team. A resolution has not yet been confirmed.

### Other limitations

- Follower Opacity may appear twice in the Keyframe Editor, although it is controlled through a single Inspector control.
- Individual Word Group Glow Softness is not animatable.
- Custom title conversion is designed for TypeBloom Studio presets. Third-party Fusion titles are not supported.
- The Styled Text keyframe must remain enabled for Word Groups to function correctly.
- Apply Styling is required after manually editing the text to update Word Group styling.

Back up your project before extensive styling changes or batch conversions.

## Changelog

### TypeBloom Studio — Version 1.0

- Single native Text+ architecture.
- Dynamic Word Groups with independent fonts, styles, colours, relative sizes and positioning.
- Global and selective Glow with independent softness controls.
- Native Outline and Drop Shadow.
- Independently animatable Drop Shadow Opacity.
- Native Write On and character-by-character Follower animations.
- Synchronised character fades across text, outline, shadow and glow.
- Animated character opacity, positioning, shear, size and softness.
- Native keyframe and curve editing directly from the Edit Page.

### TypeBloom Convert — Version 2.0

- Conversion of selected subtitles or an entire subtitle track.
- Title Source selection between Default TypeBloom Studio and Selected Media Pool Title.
- Support for personalised TypeBloom Studio presets stored in the Media Pool or Power Bins.
- Automatic display of the selected preset name.
- Automatic application of styling during subtitle conversion.
- Preservation of original text, timing, duration and line breaks.
- Creation of independent, editable TypeBloom Studio titles.
- Preservation of the original subtitle track.
- Choice of an existing or newly created video track.
- Automatic purple clip colour for converted titles when supported by DaVinci Resolve.

## License

TypeBloom is free for personal and commercial use by independent creators and freelancers, subject to the included License Terms.

Single-person businesses are also covered, provided that TypeBloom is used exclusively by the licensed individual.

Multi-person businesses, companies, agencies and teams require a separate Business License.

Redistribution and resale of the tools are not permitted.

For business licensing enquiries, please get in touch.

---

## Created for creators

Having worked in the animation industry for 15 years, I've always cared deeply about typography, movement and visual storytelling.

When I started creating my own content, I wanted the freedom to decide which words deserved emphasis, whether to highlight them at all, and how they should look and move — without spending hours editing or having to navigate complex Fusion compositions.

That's why I created TypeBloom.

And now, I'd love to share these tools with you.

## Support TypeBloom

If you find TypeBloom useful and would like to support its continued development, you can buy me a coffee.

**[Buy me a coffee](https://buy.stripe.com/eVqdR92sH1eu7yf9qn7Zu04)**

*Your support is always appreciated, never required.*

## Contact

contact@lenakonstantinidi.com

[Official TypeBloom website](https://www.lenakonstantinidi.com/typebloom)

---

© 2026 TypeBloom by Lena Konstantinidi.
