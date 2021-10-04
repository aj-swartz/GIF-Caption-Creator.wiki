This page displays the documentation of the `Config.json`'s parameters for the latest version of the program.

### Emoji Indicators
⚠️ - Possibly unexpected events.<br>ℹ️ - Additional tips about program usage.

---

# Text
`Content`
<br>&emsp;&emsp;User's caption text. Supports emojis in <a href=http://github.com/carpedm20/emoji/blob/master/emoji/unicode_codes/en.py#L10 target=_blank>**English language**</a> that **have to be** in the Unicode format (`🐍`) **or** between colons. (`:snake:`)<br>

- ℹ️ If empty, user will have to enter text manually through the command line window.
- If the user's text will contain a quotation mark (`"`) or escape character (`\`) the text have to be configured as in the following examples:

  | Base | Result |
  |:-:|:-:|
  | `Yea, I've played \"Helltaker\"` | `Yea, I've played "Helltaker"` |
  | `This is ''Example Text''` | `This is "Example Text"` |
  | `_{bs}| VIP |/_` | `_\| VIP |/_`  |

<br>

`Additional_Wrap`
<br>&emsp;&emsp;**Decreases** text wrap width value. **Default is `3`**.

<br>

`Kerning`
<br>&emsp;&emsp;Pixels space between all characters, including emojis. **Default is `-1`**.

<br>

`Replacements`
<br>&emsp;&emsp;Dictionary containing manual string replacements.

# Emoji
`API_Type`
<br>&emsp;&emsp;Used to create emoji images used in `Content`. **Default is `1`**.
  - ℹ️ If `1` selects `EmojiCDN`.
    - ℹ️ <a href=http://www.webfx.com/tools/emoji-cheat-sheet target=_blank>**Roughly** supported emoji input list</a>
    - ℹ️ <a href=http://github.com/benborgers/emojicdn#emoji-style target=_blank>Supported styles list</a>
    - ⚠️ `PIL.UnidentifiedImageError` exception will be thrown in the case of unsupported emoji on the current style.
  - ℹ️ If `2` selects `auepa`.
    - <a href=http://github.com/kubinka0505/auepa/wiki/Image-Styles target=_blank>`auepa` image styles documentation</a>
	- ⚠️ **The more emojis a certain style has, the slower web scraping for them will be.**

<br>

`Style_if_1`
<br>&emsp;&emsp;Selects emoji style.
<br>&emsp;&emsp;-⚠️ **Works only if `API Type` is `1`!**
<br>&emsp;&emsp;-⚠️ **Accepts integers only!**

<br>

`Vendor_if_2`
<br>&emsp;&emsp;Selects emojis vendor.
<br>&emsp;&emsp;- ⚠️ **Works only if `API Type` is `2`!**

<br>

`Version_if_2` - Selects emojis version.
<br>&emsp;&emsp;- ⚠️ **Works only if `API Type` is `2`!**

---

# Media
## Image
`URL_or_Path`
<br>&emsp;&emsp;**Direct** media URL / Path. <a href=http://en.wikipedia.org/wiki/FFmpeg#Supported_formats target=_blank>It can be any Image/Video format that FFmpeg supports</a>.
  - If `clipboard`, fetches the clipboard of the user.
  - If empty, asks user for the file selection.
    - In case of abortion, the user will be asked to enter the URL or absolute path to the image manually through the command line window.
  - ⚠️ **If the user's operating system is Windows, backslashes have to be replaced with slashes!**

<br>

`Scale_Back`
<br>&emsp;&emsp;Scales image to its original first frame width and height after processing. **Default is `false`**.
<br>&emsp;&emsp;- ⚠️ **Degrades image quality if image width is higher than __450 pixels__!**

<br>

`Watermark`
<br>&emsp;&emsp;Adds an old iFunny watermark in the bottom right corner of the caption field. **Default is `false`**.

---

## Video

### Duration
`Start`
<br>&emsp;&emsp;Video start value in <a href=http://trac.ffmpeg.org/wiki/Seeking#Timeunitsyntax target=_blank>suitable FFmpeg format</a>.

<br>

`End`
<br>&emsp;&emsp;Encodes video for given amount of **seconds**.

### Audio
`URL_or_Path`
<br>&emsp;&emsp;**Direct** audio URL / Path. <a href=http://en.wikipedia.org/wiki/FFmpeg#Supported_formats target=_blank>It can be any audio format that FFmpeg supports</a>
<br>&emsp;&emsp;- ⚠️ **This is not captioning a video - it adds given audio to the image and outputs it as `MP4` video!**

<br>

`Channels`
<br>&emsp;&emsp;Amount of channels in audio file. **Default is `2`**.
  | Value | Output |
  |:-:|:-:|
  | `1` | Mono |
  | `2` | Stereo |
  | `3` | Left → Mono |
  | `4` | Right → Mono |

<br>

`Bitrate`
<br>&emsp;&emsp;Bitrate of the video's audio. (kb/s)
<br>&emsp;&emsp;- ℹ️ **Ignored when higher than original input.**

<br>

`Keep_Image`
<br>&emsp;&emsp;Default is `false`.

# Font
`Type`
<br>&emsp;&emsp;Defines font style used as a caption text. **Default is `2`**.
<br>&emsp;&emsp;- ℹ️ [Custom Fonts Instruction](http://github.com/kubinka0505/iFunny-Captions/wiki/Custom-Fonts)

  | Value | Output |
  |:-:|:-:|
  | `0` | Random |
  | `1` | `Roboto Condensed Black`<br>Android font. (used in the app to 2021) |
  | `2` | `Futura Condensed Extra Bold`<br>iOS font |

# Settings
`Delay`
<br>&emsp;&emsp;Single frame display time. (![](http://latex.codecogs.com/svg.latex?%5Cinline%20%5Clarge%20%7B%5Ccolor%7BGray%7D%5Cfrac%7Bn%7D%7B100%7D%7D)) **Default is `5`**.
  - If `1` - Delay (in code) is `2`, but removes every 2nd frame, so it tries to appear as the Delay was smaller.
    - ⚠️ **Inputted `Delay` is increased by `1` in code sometimes.**

---

## Caption Design
`Percentage_Elements_Size`
<br>&emsp;&emsp;Fully configurable caption design, maintaining elements size manipulation.

<br>

`Colors`
<br>&emsp;&emsp;Caption elements colors.

---

## Optimize
`Enabled`
<br>&emsp;&emsp;**Default is `true`**.

<br>

### `PNGQuant` - static images compressor
- `Colors`
<br>&emsp;Target amount of colors in the final image. **Default is `256`**.
<br>&emsp;- ⚠️ **Number has to be to the power of `2` and cannot exceed `256`!**

<br>

- `Speed` - **Default is `1`**.
<br>&emsp;- ⚠️ **The smaller the number, the smaller file size! (extends the processing time)**

### `Gifsicle` - dynamics images manipulation tool
- `Colors`
<br>&emsp;&emsp;As above.

<br>

- `Lossy`
<br>&emsp;Lossy compression value. **Default is `200`**.
<br>&emsp;- ⚠️ In some cases, GIFs can result in **larger file size**.

---

## Dark Mode
Changes the colors of the Font to `#A0A0A0` and Caption Field to `#141414`. (default)
<br><br>
`Enabled`
<br>&emsp;&emsp;**Default is `false`**.

`After_Hour`
<br>&emsp;&emsp;Activates after set hour in **24-hour time format**. **Default is `22`**.

---

## Packages
`Logs`
<br>&emsp;&emsp;**Default is `false`.**
<br>&emsp;&emsp;- ℹ️ **Enabling this option will turn ALL the packages to verbose mode!**

---

## Colored_Prints
`Enabled`
<br>&emsp;&emsp;**Default is `false`**.

<br>

`Colors`
<br>&emsp;&emsp;HEX representation of outputted colors in prints.

---

`Open_Folder`
<br>&emsp;&emsp;Self-explanatory. Does it after making the caption. **Default is `true`**.

<br>

`Time_Logs`
<br>&emsp;&emsp;Displays information about image creation time. **Default is `true`**.

<br>

`Sound`
<br>&emsp;&emsp;Prints a ring character - `BEL` (<kbd>CTRL</kbd> + <kbd>G</kbd>) on exceptions and other important messages. **Default is `true`**.