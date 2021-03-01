# Cache System 🗃️

Cache system is a brand-new feature introduced in version `2.9`.
- ⚠️ It **cannot** be disabled.
- ℹ️ The only way to bypass it to use Google Colab notebook.

It involves moving non-static image frames to the operating system's temporary files folders, and then copying them to the base program's directory. The main reason for making this is to not waste time while making the captions with the same non-static image.
- ℹ️ Program copies the raw - non-captionized frames of the image to its temporary folder.
- ℹ️ After exporting, the frames are not modified in any way.
- ⛔ **In case of the issue image folder NEEDS TO BE DELETED MANUALLY BY THE USER IN ORDER TO RE-EXPORT FRAMES.**

# Folders
Frames are saved to following folders:

On `Windows`:
- `%Temp%\iFunny_Cache\Captions\Frames\x`

On `Linux` & `MacOS`:
- `/tmp/iFunny_Cache/Captions/Frames/x`

ℹ️ `x` stands for Image URL without some characters that Windows forbids to create a folder with.
- ⚠️ This applies to all operating systems due to laziness.