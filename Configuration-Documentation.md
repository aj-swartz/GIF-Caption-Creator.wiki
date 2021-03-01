# `Config.JSON` Documentation 📝
The following page displays the documentation of `Config.json` the file's parameters.

### Emoji indicators
⚠️ - Possibly unexpected events.

ℹ️ - Tips about how to use the program.

---

## Text

`Content` - User's caption text. Supports emojis in **English language** that **have to be** Unicode (`🐍`) **or** between semicolons. (`:snake:`)
- If Your text will contain `"` or `\` You will have to configure Your text like in these examples:
  - `Yea, I've played "Helltaker"` → `Yea, I've played \"Helltaker\"`
  - `_\| VIP |/_` → `_\\| VIP |/_`
- ℹ️ Text supports newline character as `{newline}`.

`Additional_Wrap` - **Decreases** text wrap width value. **Default is 3**.
  - ℹ️ If the value is `false` then it's `0`.
 
 `Kerning` - Pixels space between characters. **Default is -1**.

## Emoji

`API Type` - API type used to create emoji images used in `Content` **Default is `1`**.
  - ℹ️ If `1` selects `emojicdn`.
    - ℹ️ [**Roughly** supported emoji input list](https://www.webfx.com/tools/emoji-cheat-sheet/)
    - ℹ️ [Supported style list](https://github.com/benborgers/emojicdn#emoji-style)
    - ⚠️ The program will throw `PIL.UnidentifiedImageError` Exception if it will get unsupported emoji **on the current style**!
  - ℹ️ If `2` selects `auepa`.
    - [`auepa` image styles documentation](https://github.com/kubinka0505/auepa/wiki/Image-Styles)
	- ⚠️ **Very slow. The more emojis certain style has, the slower web scraping for them will be.**
  - ⚠️ **Use with caution!** Different styles can result in larger emojis!

`Style_if_1` - Selects emoji style.
  - ⚠️ **Works only if `API Type` is `1`!**

`Vendor_if_2` - Selects emojis vendor.
  - ⚠️ **Works only if `API Type` is `2`!**

`Version_if_2` - Selects emojis version.
  - ⚠️ **Works only if `API Type` is `2`!**

## Image
`URL / Path` - **Direct** media URL / Path. [It can be any Image/Video format that FFmpeg supports](https://en.wikipedia.org/wiki/FFmpeg#Supported_formats).
  - ⚠️ If You want to non-URL image **and if You are on Windows, You need to add replace backslashes with normal slashes!**
  - ℹ️ **This process can be interrupted by raising `KeyboardInterrupt`. (<kbd>CTRL</kbd> + <kbd>C</kbd>)**

## Font
`Type` - Defines font style used as a caption text. **Default is `2`**.
  - `0` - Random.
  - `1` - `Roboto Condensed Black` - Android font.
  - `2` - `Futura Extra Black Condensed Regular` - iOS font.

## Settings

`Delay` - Single frame display time. (in milliseconds) **Default is `5`**.
  - If `0` - It should not change its original value.
  - If `1` - Delay (in code) is `2`, but removes every 2nd frame, so it tries to *appear* as the Delay was smaller.
    - ⚠️ **Inputted `Delay` is increased by `1` in code sometimes**.

---

### Optimize
**GIF** file size reduction. (`gifsicle` encoder)
  - `Enable` - **Default is `true`**.
  - `Lossy` - LZW lossy compression value. **Default is `200`**.
  - ⚠️ In **rare** cases GIFs can result in **larger file size, despite** that they are being *optimized*.

---

`Dark_Mode` - Changes the colors of the Font to `#A0A0A0` and Caption Field to `#141414`.
  - `Enable` - **Default is `false`**.
  - `After_Hour` - Activates after set hour in **24-hour time format**. **Default is `22`**.

`Colored_Prints` - **Default is `false`**.
  - ℹ️ Conditional statement for checking system is not executed since there is possibility to work on other systems.

`FFmpeg_Location` - The FFmpeg static executable binary file location. Made in the case when You have it somewhere else on Your computer.
  - ⚠️ **If You are on Windows, You need to add replace backslashes with slashes!**
  - ℹ️ **Default is `null`** - program assumes that file it's located in the folder where `__init__.pyw` is.

`Time_Logs` - Displays information about image creation time. **Default is `false`**.

`Sound` - Prints a ring character `` on exceptions and other important messages. **Default is `true`**.