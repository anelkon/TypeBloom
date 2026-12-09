
<p align="center">
  <img src="typebloom-logo.png" alt="TypeBloom" width="600">
</p>

Creative typography tools for DaVinci Resolve.

**Multiple fonts. Multiple styles. One layer.**

Turn ordinary subtitles into expressive, animated typography. Highlight individual words, experiment with fonts, colours and movement, and bring your message to life — all within the same layer, directly from the Edit Page.

Less complexity, more creativity.

**[Download TypeBloom — Free](https://www.lenakonstantinidi.com/typebloom)**

---

## TypeBloom Studio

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

## TypeBloom Convert

### From subtitles to creative typography.

Transform your existing subtitles into fully editable TypeBloom titles, ready to style and animate.

- Convert selected subtitles or an entire subtitle track
- Preserve original text, timing, duration and line breaks
- Keep your original subtitle track intact
- Create independent, editable TypeBloom titles
- No AI subscription required

---

## Download

The complete TypeBloom package includes:

- TypeBloom Studio
- TypeBloom Convert
- Installation instructions
- License terms

The complete user guide is available on the official TypeBloom website.

[Download from the official TypeBloom website](https://www.lenakonstantinidi.com/typebloom)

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

## Quick Start Guide

### 1. TypeBloom Convert

1. Create or import your subtitles into your timeline.
2. Launch TypeBloom Convert from Workspace → Scripts → TypeBloom Convert.
3. Choose **Selected subtitles** or **All subtitles from track**.
4. Choose **Create new Video Track** or **Use existing Video Track**.
5. Check the number of subtitles to convert.
6. Click **Convert to TypeBloom**.

Your converted titles preserve the original subtitle text, timing, duration and line breaks. They are marked in purple when supported by DaVinci Resolve.

Your original subtitle track remains intact.

### 2. TypeBloom Studio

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

## Compatibility

TypeBloom Studio 1.0 and TypeBloom Convert 1.0 have been tested together in DaVinci Resolve Studio 21.2.1 on macOS.

Compatibility with Windows, the free edition of DaVinci Resolve and other Resolve versions has not yet been verified.

## Known Limitations

- Undo/Redo may not reliably restore Word Group styling. This issue has been reported directly to Blackmagic Design (support ticket #592286534). A resolution has not yet been confirmed.
- Follower Opacity may appear twice in the Keyframe Editor, although it is controlled through a single Inspector control.
- Individual Word Group Glow Softness is not animatable.
- The Styled Text keyframe must remain enabled for Word Groups to function correctly.
- Apply Styling is required after editing the text to update Word Group styling.

Save your project before extensive styling or batch conversions.

## Changelog

### Version 1.0

Initial release of TypeBloom Studio and TypeBloom Convert.

**TypeBloom Studio**

- Single native Text+ architecture.
- Dynamic Word Groups with independent fonts, styles, colours, relative sizes and positioning.
- Global and selective Glow with independent softness controls.
- Native Outline and Drop Shadow.
- Independently animatable Drop Shadow Opacity.
- Native Write On and character-by-character Follower animations.
- Synchronised character fades across text, outline, shadow and glow.
- Animated character opacity, positioning, shear, size and softness.
- Native keyframe and curve editing directly from the Edit Page.

**TypeBloom Convert**

- Conversion of selected subtitles or an entire subtitle track.
- Preservation of original text, timing, duration and line breaks.
- Creation of independent, editable TypeBloom Studio titles.
- Preservation of the original subtitle track.
- Choice of an existing or newly created video track.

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
