This page displays the documentation of the `Config.json`'s parameters for the latest version of the program.

### Emoji Indicators
⚠️ - Possibly unexpected events.

ℹ️ - Additional tips about program usage.

---

## Text
`Content` - User's caption text. Supports emojis in **English language** that **have to be** Unicode (`🐍`) **or** between colons. (`:snake:`)
- If the user's text will contain a quotation mark (`"`) or escape character (`\`) the text have to be configured as in the following examples:
  - `Yea, I've played "Helltaker"` → `Yea, I've played \"Helltaker\"`
  - `This is "Example Text"` → `This is ''Example Text''`
  - `_\| VIP |/_` → `_{bs}| VIP |/_`
- ℹ️ If empty, user will have to enter text manually through the command line window. **In this case, the above rule don't need to be obeyed.**

`Additional_Wrap` - **Decreases** text wrap width value. **Default is `3`**.

`Kerning` - Pixels space between all characters, including emojis. **Default is `-1`**.

`Replacements` - Manual string replacements. **Following examples are default**:
  - `''` → `""` (`"''": "\"\""`)
  - `{bs}` → `\` (`"{bs}": "\\"`)

## Emoji
`API_Type` - Used to create emoji images used in `Content` **Default is `1`**.
  - ℹ️ If `1` selects `EmojiCDN`.
    - ℹ️ [**Roughly** supported emoji input list](https://www.webfx.com/tools/emoji-cheat-sheet/)
    - ℹ️ [Supported styles list](https://github.com/benborgers/emojicdn#emoji-style)
    - ⚠️ `PIL.UnidentifiedImageError` exception will be thrown in the case of unsupported emoji. (**current style**)
  - ℹ️ If `2` selects `Auepa`.
    - [`auepa` image styles documentation](https://github.com/kubinka0505/auepa/wiki/Image-Styles)
	- ⚠️ **Very slow. The more emojis a certain style has, the slower web scraping for them will be.**

`Style_if_1` - Selects emoji style.
  - ⚠️ **Works only if `API Type` is `1`!**
  - ⚠️ **Accepts integers only!**

`Vendor_if_2` - Selects emojis vendor.
  - ⚠️ **Works only if `API Type` is `2`!**

`Version_if_2` - Selects emojis version.
  - ⚠️ **Works only if `API Type` is `2`!**

## Image
`URL_or_Path` - **Direct** media URL / Path. [It can be any Image/Video format that FFmpeg supports](https://en.wikipedia.org/wiki/FFmpeg#Supported_formats).
  - If `clipboard`, fetches the clipboard of the user. **Program will not validate this!**
  - If empty, asks user for the file selection.
    - If file selection is aborted, the user will have to enter URL or absolute path to the image manually through the command line window.
  - ⚠️ **If the user's operating system is Windows, backslashes have to be replaced with slashes!**
  - ℹ️ **This process can be interrupted by raising `KeyboardInterrupt`. (<kbd>CTRL</kbd> + <kbd>C</kbd>)**

`Scale_Back` - Scales image to its original first frame width and height after processing.
  - ⚠️ **Degrades image quality if image width is higher than __450 pixels__!**

## Font
`Type` - Defines font style used as a caption text. **Default is `2`**.
  - `0` - Random.
  - `1` - `Roboto Condensed Black` - Android font. (used in the app to 2021)
  - `2` - `Futura Extra Black Condensed Regular` - iOS font.
  - ℹ️ **[Custom Fonts Instruction](https://github.com/kubinka0505/iFunny-Captions/wiki/Custom-Fonts)**

## Settings
`Delay` - Single frame display time. (<img src=https://latex.codecogs.com/svg.latex?%5Cinline%20%5Clarge%20%5Cfrac%7Bn%7D%7B100ms%7D>) **Default is `5`**.
  - If `0` - It should not change its original value.
  - If `1` - Delay (in code) is `2`, but removes every 2nd frame, so it tries to appear as the Delay was smaller.
    - ⚠️ **Inputted `Delay` is increased by `1` in code sometimes.**

`Percentage_Elements_Size` - Fully configurable caption design, maintaining elements size manipulation.

---

### Optimize
- `Enabled` - **Default is `true`**.

#### `PNGQuant` - static images compressor
  - `Colors` - Target amount of colors in the final image. **Default is `256`**.
  - ⚠️ **Number has to be to the power of `2` and cannot exceed `256`!**
  - `Speed` - **Default is `1`**.
  - ⚠️ **The smaller the number, the smaller file size! (extends the processing time)**

#### `Gifsicle` - dynamics images manipulation tool
  - `Lossy` - Lossy compression value. **Default is `200`**.
  - ⚠️ In some cases, GIFs can result in **larger file size**.

---

`Dark_Mode` - Changes the colors of the Font to `#A0A0A0` and Caption Field to `#141414`.
  - `Enabled` - **Default is `false`**.
  - `After_Hour` - Activates after set hour in **24-hour time format**. **Default is `22`**.

---

### Packages

#### Location
  - `FFmpeg` - **Default is `null`.**

  - `Gifsicle` - **Default is `null`.**

  - `PNGQuant` - **Default is `null`.**
- `Logs` - **Default is `false`.**
  - ℹ️ **Enabling this option will turn ALL the packages to verbose mode!**

---

### Colored_Prints
  - `Enabled` - **Default is `true`**.
  - `Colors` - HEX representations of outputted colors in prints.

`Open_Folder` - Self explanatory. Does it after making the caption. **Default is `true`**.

`Time_Logs` - Displays information about image creation time. **Default is `true`**.

`Sound` - Prints a ring character - `BEL` (<kbd>CTRL</kbd> + <kbd>G</kbd>) on exceptions and other important messages. **Default is `true`**.