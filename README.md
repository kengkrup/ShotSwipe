# ShotSwipe

Cull photos by swiping. You look at one photo at a time and press → to keep it or ← to reject it. When you are done, ShotSwipe copies the photos you kept to a separate folder. Your original folder is never changed.

ShotSwipe does not pick photos for you. Every decision is yours.

![ShotSwipe showing one photo with keep and reject buttons](docs/screenshot.png)

## Install

1. [Download ShotSwipe-setup.exe](https://github.com/kengkrup/ShotSwipe/releases/latest/download/ShotSwipe-setup.exe).
2. Open it and follow the steps. You do not need administrator rights.
3. If Windows shows **Windows protected your PC**, choose **More info**, then **Run anyway**. It appears because the installer is not code-signed yet.

You need Windows 10 or 11, 64-bit, and about 80 MB of space.

## Use it

1. Choose a folder of photos, or drop one on the window.
2. Swipe with the mouse, click the buttons, or use the keyboard.
3. When you are done, give the new folder a name, choose where it goes, and press **Copy kept photos**.

The first time, a short lesson shows how to swipe. **How to use** opens it again.

| Key | Action |
| --- | --- |
| → | Keep |
| ← | Reject |
| Ctrl+Z or Backspace | Undo, as many steps as you like |
| ↑ ↓ | Look at other photos without deciding |
| Z, or click the photo | Zoom to 100% to check focus |
| Mouse wheel | Zoom |

Rejected photos disappear from the list so you only see what is left. Use **Kept** and **Rejected** at the top to review either group and change your mind.

## Split by person

At events you often need the photos of one person. Press **Split by person**, let ShotSwipe find the faces, and choose somebody. You then see and cull only their photos, and **Copy kept photos** copies the ones you keep to a folder of their own, such as `<folder>_person-3` or `<folder>_Ann` once you add a name. You can also type another folder name before copying.

To deliver to a whole family at once, press **Make a group**, choose everyone who belongs together, and give the group a name. Every photo that shows at least one of them, alone, in pairs or all together, then goes to a single folder such as `<folder>_Ann's family`, each photo once.

- You can go on culling while faces are being searched.
- If one person shows up twice, use **Merge duplicates**. That is for one person found twice; a group is for different people. If a photo does not show the person, press **Not Person 3** or N. Both can be undone.
- A photo has one decision. Rejecting it while looking at one person rejects it for everybody in it.
- It can miss faces that are turned away, blurred, covered or very small, and it can mix people up. Check again before you deliver.
- Faces are found and compared on your computer only. The result is stored in your Windows profile, not with your photos, and **Delete the face data of this folder** removes it.

In some countries face data is protected by law, such as the PDPA in Thailand and the GDPR in Europe. Make sure you may use it for your work.

## If something goes wrong

Every decision is saved to disk the moment you make it. If the program or the computer stops, ShotSwipe tells you the next time it starts and takes you back to where you were, with undo still working.

To tell the author about a problem, press **Report a problem** on the start screen, or **Report this** next to an error. ShotSwipe shows the version, the Windows version and the last error, without folder or photo names. It copies the text and opens the report page. Nothing is sent until you send it there.

## Updates

When ShotSwipe opens, it checks whether there is a newer version and offers it on the start screen. Press **Update now** and it downloads, installs and opens again by itself, with your choices, people and groups in place. Press **Later** to go on with the version you have. Without internet, everything else works as usual.

Only updates signed by the author are installed.

The interface is available in Thai and English.

## What happens to your files

- The source folder is only read. Nothing in it is moved, renamed, edited or deleted.
- Kept photos are copied to `<folder>_selected` next to the source, or to a folder name and place you choose. Photos of one person or group go to a separate folder beside it, with a name you can also change. ShotSwipe refuses a folder that another person, group or the whole set is using, so their photos do not mix. Each copy is compared with its original byte for byte.
- Rejected photos stay where they are. They are just not copied.
- A RAW file, its JPEG and its XMP sidecar with the same name count as one photo and are copied together.
- If you change your mind and copy again, copies of photos you no longer keep are removed from the output folder. Copies you have edited, and files ShotSwipe did not put there, are left alone.
- Photos never leave your computer. ShotSwipe has no account, no tracking and no uploads. The only thing it does online by itself is ask GitHub for the newest version number when it opens.

## Supported files

| Format | Status |
| --- | --- |
| JPEG | Tested |
| Canon CR2 | Tested with files from an EOS 6D |
| PNG, WebP | Shown as they are |
| CR3, CRW, NEF, NRW, ARW, SR2, DNG, RAF, ORF, RW2, PEF, SRW, 3FR, IIQ, RWL, X3F | Uses the embedded JPEG. Not tested with real files yet |
| HEIC, AVIF, TIFF | Listed and copied, but the photo may not be shown |

RAW files are shown using the JPEG preview the camera stores inside them, which is why browsing is fast. The preview has the camera's own look, not your RAW editor's. An EOS 6D stores a full-size preview, but some cameras store a smaller one, so 100% zoom may show less detail than the RAW file holds.

## Requirements

ShotSwipe uses Microsoft Edge WebView2, which is part of Windows 11. The installer adds it if it is missing.

## Support

ShotSwipe is free.

<!-- DONATE: replace this comment with your link, for example:
If it saves you time, you can [support its development](https://...). -->

## License

Free for personal and commercial use. Photos you cull with ShotSwipe are entirely yours, with no credit needed. See [LICENSE](LICENSE) for the terms and [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt) for the open-source components it includes.
