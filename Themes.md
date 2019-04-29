Themes are .json files that sets the UI's fonts and colors.
You can quickly switch themes by navigating to the [userData](https://github.com/GitSquared/edex-ui/wiki/userData)`/themes` folder and clicking/tapping a theme file on the filesystem display, but you will need to edit your [settings file](https://github.com/GitSquared/edex-ui/wiki/settings.json) to make any change permanent.

## Included themes
As of this writing there are 5 themes included in eDEX ([see this directory for more up-to-date information](https://github.com/GitSquared/edex-ui/tree/master/src/assets/themes)). They are mirrored in the [userData](https://github.com/GitSquared/edex-ui/wiki/userData)`/themes` folder. If you want to create your own theme, you should save it as a new file instead of overwriting an included theme, otherwise it will get removed the next time you launch eDEX.

## Theme names
Themes are identified by their filename, without the `.json` extension.

A "valid" name is any [provided themes](https://github.com/GitSquared/edex-ui/tree/master/src/assets/themes)' name, and/or the name of any user-provided theme you might have copied in the [userData](https://github.com/GitSquared/edex-ui/wiki/userData)`/themes` folder.

Provided themes' names might or might not be references to science-fiction movies.


## Themes structure

<div class="tg-wrap"><table style="undefined;table-layout: fixed; width: 550px">
<colgroup>
<col style="width: 90px">
<col style="width: 135px">
<col style="width: 325px">
</colgroup>
  <tr>
    <td rowspan="6"><br>colors</td>
    <td>r</td>
    <td>Red value for the main color.</td>
  </tr>
  <tr>
    <td>g</td>
    <td>Green value for the main color.</td>
  </tr>
  <tr>
    <td>b</td>
    <td>Blue value for the main color.</td>
  </tr>
  <tr>
    <td>black</td>
    <td>Fallback all-black color. You should set this to white for an inverted (bright) theme.</td>
  </tr>
  <tr>
    <td>light_black</td>
    <td>Background color.<br></td>
  </tr>
  <tr>
    <td>grey</td>
    <td>Color used for the background dots effect.</td>
  </tr>
  <tr>
    <td rowspan="2"><br>cssvars</td>
    <td>font_main</td>
    <td>Main font.*</td>
  </tr>
  <tr>
    <td>font_main_light</td>
    <td>Lighter font used for subtitles.*</td>
  </tr>
  <tr>
    <td rowspan="14"><br>terminal</td>
    <td>fontFamily</td>
    <td>(Monospace) font used for the terminal.*</td>
  </tr>
  <tr>
    <td>fontSize</td>
    <td>Terminal font size in pixels. Default to 15.</td>
  </tr>
  <tr>
    <td>fontWeight</td>
    <td>Font weight, defined using CSS values. Default to normal.<br></td>
  </tr>
  <tr>
    <td>fontWeightBold</td>
    <td>Font weight for text signaled as bold. Setting this to the same value as fontWeight will disable bold text in the terminal.</td>
  </tr>
  <tr>
    <td>letterSpacing</td>
    <td>Additional space between letters in pixels. Default to 0.</td>
  </tr>
  <tr>
    <td>lineHeight</td>
    <td>Line height multiplier. Default to 1.</td>
  </tr>
  <tr>
    <td>cursorStyle</td>
    <td>One of underline, block, bar.</td>
  </tr>
  <tr>
    <td>cursorBlink</td>
    <td>(Boolean) Whether the cursor should blink or not.</td>
  </tr>
  <tr>
    <td>foreground</td>
    <td>Color for regular terminal text.**<br></td>
  </tr>
  <tr>
    <td>background</td>
    <td>Terminal background. If set to a transparent value you must set allowTransparency to true.</td>
  </tr>
  <tr>
    <td>cursor</td>
    <td>Color of the cursor.</td>
  </tr>
  <tr>
    <td>cursorAccent</td>
    <td>Accent color for the cursor.</td>
  </tr>
  <tr>
    <td>selection</td>
    <td>Color for selected text. Using a semi-transparent rgba value is recommended.</td>
  </tr>
  <tr>
    <td>allowTransparency</td>
    <td>(boolean) Whether to allow the background to be (semi-)transparent.</td>
  </tr>
  <tr>
    <td rowspan="4"><br>globe</td>
    <td>base</td>
    <td>Base color for the continents.</td>
  </tr>
  <tr>
    <td>marker</td>
    <td>Color for the position marker.</td>
  </tr>
  <tr>
    <td>pin</td>
    <td>Color for the pins on the globe representing the current location and the locations of remote connections.</td>
  </tr>
  <tr>
    <td>satellite</td>
    <td>Color for satellites orbiting the globe.</td>
  </tr>
</table></div>

*Please see [the Fonts page](https://github.com/GitSquared/edex-ui/wiki/Fonts) for more information about available fonts.

**Please see [this comment](https://github.com/GitSquared/edex-ui/issues/287#issuecomment-441426617) if you're interested in more in-depth customization of the terminal color scheme.
You can also use [terminal color filters](https://github.com/GitSquared/edex-ui/wiki/Terminal-color-filters).

### `injectCSS`: hack away
In addition to the values listed above, a theme file can also provide an `injectCSS` string - *this is where the fun begins*.

As the name suggest, this string will be embedded in a `<style>` element by the theme loader script. Note that any `<` character will be converted to an html code to avoid HTML/JS injection.

This gives you total control over the styling of eDEX and allows for advanced themes. Here are some suggestions if you want to start experimenting:
- Change the background to something more funky than a dots grid - perhaps [an embedded image?](https://ezgif.com/image-to-datauri)
- Change the page's layout (perhaps put the terminal on the right edge of the screen so it's aligned with the keyboard?)
- Scale the keyboard to make it the perfect size for using eDEX on the tactile screen of your choice