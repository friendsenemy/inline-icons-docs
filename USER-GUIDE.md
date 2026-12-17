# Inline Icons for Confluence: user guide

## Add an icon
1. Edit a page and type `/Inline icon`, then press Enter.
2. Search for an icon. You can search by name ("calendar") or by meaning ("warning", "money").
3. Click an icon. The preview on the right shows how it will look.
4. Choose **Insert icon**. Double-clicking an icon inserts it straight away.

## Change an icon
Select the icon in the editor and choose the pencil (Edit). Change anything, then choose **Save**.

## Settings
| Setting | What it does |
| --- | --- |
| Colour | Ten named colours follow light and dark mode. "Custom" takes a hex colour such as `#0c66e4`, which stays the same in both modes. |
| Size | S (16 px), M (20 px), L (28 px), XL (40 px), XXL (64 px), or any value from 12 to 128 pixels. |
| Line weight | Thin, Light, Regular or Bold. |
| Background | None, a circle or a rounded square behind the icon, in a pale tint of the icon colour. |
| Label | Text shown next to the icon (up to 120 characters). |
| Description for screen readers | What a screen reader announces. If empty, the label is used; with no label, the icon's name is used. |
| Link | Makes the icon and label a link. Use `https://`, `http://`, `mailto:` or a path on your site that starts with `/`. Links to other sites ask for confirmation before opening. |
| Open in a new tab | Opens the link in a new browser tab. |

## Keyboard
- Arrow keys move through the icon grid; Enter or Space selects.
- Ctrl+Enter (Cmd+Enter on Mac) inserts or saves.

## Exports
PDF and Word exports show the label text (and keep an `https://` or `mailto:` link). The icon itself is not drawn in exports.

## Limits
- One macro draws one icon. Pages with dozens of icons load more slowly.
- Icons from other icon apps are not converted.

## Troubleshooting
| What you see | What to do |
| --- | --- |
| "Choose an icon" placeholder in the editor | The macro has no icon yet. Select it, choose Edit and pick one. |
| The Insert button is greyed out | Pick an icon first. If a link is entered, it must start with `https://`, `http://`, `mailto:` or `/`. |
| "The license for this app is not active" | A site admin needs to check the app's subscription in Manage apps. Existing icons keep working. |
| An icon looks too dark or light in dark mode | Use a named colour instead of a custom hex colour. |

## Icon credits
Icons come from the open-source Lucide project (ISC License). The license text is included with the app.

## Help
See the [support page](SUPPORT.md) or email itsdustinray@gmail.com.
