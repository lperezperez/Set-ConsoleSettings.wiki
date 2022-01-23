# Set-ConsoleSettings
![Banner](https://raw.githubusercontent.com/lperezperez/Set-ConsoleSettings/develop/Banner.svg "Set-ConsoleSettings")
> Sets default console settings

The aims of this module is to set custom global default settings for [Command prompt (cmd.exe)](https://docs.microsoft.com/windows-server/administration/windows-commands/cmd), [PowerShell for Microsoft© Windows™ (Powershell.exe), PowerShell Core (pwsh.exe)](https://aka.ms/PowerShell), [Windows™ Terminal (wt.exe)](https://aka.ms/terminal) and [Microsoft© Windows™ Subsystem for Linux (wsl.exe)](https://aka.ms/wsl).
## Load with current session profile
- Edit the `$PROFILE` and add the following code block:
```powershell
if (Test-Path <Set-ConsoleSettings module path>) {
	Import-Module <Set-ConsoleSettings module path>
	Set-ConsoleConfiguration [[-File] <String>] [-ShowInfo] [-WhatIf] [-Confirm] [<CommonParameters>]
}
```
For more information see [Set-ConsoleConfiguration](#Set-ConsoleConfiguration).
## Settings
The configuration file is stored under `./settings/ConsoleSettings.json`. The valid properties are the following:
### AutoLightMode
- Type: `boolean`.
- Default value: `false`.

Indicates whether the color scheme should be adapted to day/night light conditions.

>If specified, the [`ColorScheme`](#ColorScheme) property value must contain the prefix name of a color scheme with `dark` and `light` variations.
### ColorScheme
- Type: `string`.

Specifies the absolute path or the name of the color schema to use.
### ContinuationPrompt
- Type: `string`.
- Default value: `>>`.

Specifies the string displayed at the beginning of the subsequent lines when multi-line input is entered.
### CursorSize
- Type: `string`.
- Valid values: `Small`, `Medium` and `Large`.
- Default value: `Small`.

Specifies the percentage of a character cell that is occupied by the cursor. This setting affects the default window.
### FaceName
- Type: `string`.

Specifies the name of an alternate command window font. If the font name in empty, the system uses raster fonts.
### FontFamily
- Type: `boolean`.

Specifies whether the font is True Type.
### FontSize
- Type: `string`.
- Default value = `0x0`.

Specifies the size ([Width]x[Height]) of the command window font.
### FontWeight
- Type: `boolean`.
- Default value: `false`

Specifies whether the font is bold.
### FullScreen
- Type: `boolean`.
- Default value: `false`

Specifies whether the command window is set to open in full-screen mode.
### HistoryBufferSize
- Type: `integer`.
- Valid values: between `1` and `999`.
- Default value: `50`.

Specifies the number of commands that can be stored in each command history buffer.
### HistoryNoDup
- Type: `boolean`.
- Default value: `false`.

Specifies whether to remove duplicated history entries.
### InsertMode
- Type: `boolean`.
- Default value: `false`.

Specifies whether the user types over existing characters.
### LoadConIme
- Type: `boolean`.
- Default value: `true`.

Specifies whether the IME proxy process for the Windows 2000 console (Conime.exe) is loaded automatically when log on to Windows 2000.
### NumberOfHistoryBuffers
- Type: `integer`.
- Valid values: between `1` and `999`.
- Default value: `4`.

Specifies the number of history buffers allocated to store commands.
### OhMyPoshConfig
- Type: `string`.

Specifies the name or full path of the Oh My Posh configuration file.
### PopupColors
- Type: `string`.
- Valid values: `<ColorName>, <ColorName>` where `ColorName` can be `Black`, `DarkBlue`, `DarkGreen`, `DarkCyan`, `DarkRed`, `DarkMagenta`, `DarkYellow`, `Gray`, `DarkGray`, `Blue`, `Green`, `Cyan`, `Red`, `Magenta`, `Yellow` or `White`.
- Default value: `White, DarkCyan`.

Specifies both foreground and background colors used in popup windows by color name.
### PROMPT
- Type: `string`.
- Default value: `$P$G`.

Specifies the command prompt. %C (computer name) and %U (user name) can be used in order to extend the default prompt special character combinations (https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/prompt#remarks)
### QuickEdit
- Type: `boolean`.
- Default value: `false`.

Specifies whether user can cut and paste text by using the mouse.
### ScreenBufferSize
- Type: `string`.
- Valid values: `<width>x<height>` where both `width` and `height` are numbers between `1` and `9999`.
- Default value: `80x25`
Specifies the size of the screen buffer (the screen that is retained in memory). If the size of the screen displayed on the monitor is smaller than the screen buffer, its can be scrolled to see the entire screen.
### ScreenColors
- Type: `string`.
- Valid values: `<background>, <foreground>` where both `background` and `background` can be `Black`, `DarkBlue`, `DarkGreen`, `DarkCyan`, `DarkRed`, `DarkMagenta`, `DarkYellow`, `Gray`, `DarkGray`, `Blue`, `Green`, `Cyan`, `Red`, `Magenta`, `Yellow` or `White`.
- Default value: `Black, Gray`.

Specifies both foreground and background colors used in the console by color name.
### WindowAlpha
- Type: `integer`.
- Valid values: An integer number between `1` and `255`.
- Default value: `255`.

Specifies the opacity of the console window (where 0 is transparent and 255 is opaque).
### WindowSize
- Type: `string`.
- Valid values: `<width>x<height>` where both `width` and `height` are numbers between `1` and `9999`.
- Default value: `80x25`

Specifies the size of the screen in characters.
## Color schemes
The color schema is a [JSON 2020-12 schema](https://json-schema.org/specification.html) containing the [`[ConsoleColor]`](https://docs.microsoft.com/en-us/dotnet/api/system.consolecolor) enumeration indexes with the following format as the property name: `ColorTableXX` where `XX` represents an integer between `0` to  `15` padded left by `0`.
```json
{
//Color index     Hex Value     ConsoleColor enumeration     Cmd color    ANSI color     
//---------------------------------------------------------------------------------------
  "ColorTable00": "<#HexValue>", // ConsoleColor.Black       Black        Black          
  "ColorTable01": "<#HexValue>", // ConsoleColor.DarkBlue    Blue         Blue           
  "ColorTable02": "<#HexValue>", // ConsoleColor.DarkGreen   Green        Green          
  "ColorTable03": "<#HexValue>", // ConsoleColor.DarkCyan    Aqua         Cyan           
  "ColorTable04": "<#HexValue>", // ConsoleColor.DarkRed     Red          Red            
  "ColorTable05": "<#HexValue>", // ConsoleColor.DarkMagenta Purple       Magenta        
  "ColorTable06": "<#HexValue>", // ConsoleColor.DarkYellow  Yellow       Yellow         
  "ColorTable07": "<#HexValue>", // ConsoleColor.Gray        White        White          
  "ColorTable08": "<#HexValue>", // ConsoleColor.DarkGray    Gray         Bright Black   
  "ColorTable09": "<#HexValue>", // ConsoleColor.Blue        Light Blue   Bright Blue    
  "ColorTable10": "<#HexValue>", // ConsoleColor.Green       Light Green  Bright Green   
  "ColorTable11": "<#HexValue>", // ConsoleColor.Cyan        Light Aqua   Bright Cyan    
  "ColorTable12": "<#HexValue>", // ConsoleColor.Red         Light Red    Bright Red     
  "ColorTable13": "<#HexValue>", // ConsoleColor.Magenta     Light Purple Bright Magenta 
  "ColorTable14": "<#HexValue>", // ConsoleColor.Yellow      Light Yellow Bright Yellow  
  "ColorTable15": "<#HexValue>"  // ConsoleColor.White       Bright White Bright White   
}
```
## Methods
### Assert-DayLight
>Asserts if currently a light theme should be used.

Gets a value indicating whether the theme will match light ($true) or dark ($false).
#### Syntax
```powershell
Assert-DayLight [-GeoLocation] [[-Sunrise] <DateTime>] [[-Sunset] <DateTime>] [<CommonParameters>]
```
#### Examples
PS > Assert-DayLight

Asserts if currently a light theme should be used based on the current Windows theme.

PS > Assert-DayLight -GeoLocation

Asserts if currently a light theme should be used based on the current device time (daylight hours based through the device Geo-Location).

PS > Assert-DayLight -GeoLocation -Sunrise "7:00" -Sunset "20:00"

Asserts if currently a light theme should be used based on the current device time (daylight hours based through the device Geo-Location). In case Geo-Location could not be retrieved, the sunrise and sunset hours specified will be used to check if currently is day light.

#### Parameters
##### -GeoLocation &lt;SwitchParameter&gt;

```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
##### -Sunrise &lt;DateTime&gt;

```
Required?                    false
Position?                    1
Default value                ("8:00" | Get-Date)
Accept pipeline input?       false
Accept wildcard characters?  false
```
##### -Sunset &lt;DateTime&gt;
Indicates the local sunrise time when the `Geolocation` switch is set (in case its cannot be retrieved through the device Geo-Location).
Its default value is: 8:00AM
```
Required?                    false
Position?                    2
Default value                ("19:00" | Get-Date)
Accept pipeline input?       false
Accept wildcard characters?  false
```
#### Notes
By default, this method uses the current Windows theme (for coherence with system light mode).
### Get-FrontEnd
>Gets the frontend name.

Gets the current process host name.
#### Syntax
```powershell
Get-FrontEnd [<CommonParameters>]
```
### Set-ConsoleConfiguration
>Sets the console settings.

Sets the default console settings for command prompt (cmd.exe), PowerShell (PowerShell.exe), PowerShell Core (pwsh.exe) and Windows Subsystem for Linux (wsl.exe).
#### Syntax
```powershell
Set-ConsoleConfiguration [[-File] <String>] [-ShowInfo] [-WhatIf] [-Confirm] [<CommonParameters>]
```
#### Examples
PS > Set-ConsoleConfiguration

Sets the console settings specified in the default configuration file at .\Settings\ConsoleSettings.json.

PS > Set-ConsoleConfiguration -File .\Path\To\Settings.json

Sets the console settings specified in the -File parameter.

PS > Set-ConsoleConfiguration -File .\Path\To\Settings.json -ShowInfo

Sets the console settings specified in the -File parameter and shows info of the current console instance.

PS > Set-ConsoleConfiguration -ShowInfo

Sets the console settings specified in the default configuration file at .\Settings\ConsoleSettings.json and shows info of the current console instance.

#### Parameters
##### -File &lt;String&gt;
The file path (or file name without extension under 'Settings' directory) that contains the console settings.
```
Required?                    false
Position?                    1
Default value                "$PSScriptRoot\Settings\ConsoleSettings.json"
Accept pipeline input?       false
Accept wildcard characters?  false
```
##### -ShowInfo &lt;SwitchParameter&gt;
Shows the console information when starts.
```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
##### -WhatIf &lt;SwitchParameter&gt;

```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
##### -Confirm &lt;SwitchParameter&gt;

```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
### Show-ANSIColor
>Shows the ANSI colors.

Shows the current 16/256 ANSI colors (16 by default).
#### Syntax
```powershell
Show-ANSIColor [-Full] [<CommonParameters>]
```
#### Examples
PS > Show-ANSIColor

Shows the current 16 ANSI colors.

PS > Show-ANSIColor -Full

Shows the current 256 ANSI colors.

#### Parameters
##### -Full &lt;SwitchParameter&gt;
Shows the 256 ANSI foreground and background colors.
```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
### Show-ConsoleColor
>Shows the current console colors.

Shows the current console colors and, optionally, the colors specified to the different tokens.
#### Syntax
```powershell
Show-ConsoleColor [-Basic] [-PsReadLine] [<CommonParameters>]
```
#### Examples
PS > Show-ConsoleColor

Shows the current console colors and the colors specified to all registered tokens.

PS > Show-ConsoleColor -Basic

Shows the current console colors and the colors specified to basic tokens.

PS > Show-ConsoleColor -PsReadLine

Shows the current console colors and the colors specified to PSReadLine tokens.

#### Parameters
##### -Basic &lt;SwitchParameter&gt;
A value indicating whether to show the colors of the basic tokens.
```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
##### -PsReadLine &lt;SwitchParameter&gt;
A value indicating whether to show the colors of the PSReadline tokens.
```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
### Show-ConsoleInfo
>Shows the current console information.

Shows the current console session details (including OS, frontend and CLI).
#### Syntax
```powershell
Show-ConsoleInfo [<CommonParameters>]
```
