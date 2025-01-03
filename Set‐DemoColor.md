# Description

Changes a color used by syntax highlighting. Colors MUST be in [ASCII/ANSI escape sequence](https://en.wikipedia.org/wiki/ANSI_escape_code#Colors) format! 3-/4-bit, 8-bit, and 24-bit color formats are accepted.

| ⚠️ Warning  |
|:------------|
| Syntax highlight is performed as the command, segment, or file is added to the demo. Changing the color does not automatically update syntax highlighting! Use the -Update parameter on the last color change to trigger reprocessing of syntax highlighting. |

The following table contains the valid color names and their default escape sequence (minus the escape character):

| Color Name  | Color (ASCII escape sequence)  | Description |
|:------------|:-------------------------------|:------------|
| Variable    | [38;2;0;255;0m | Variable identifier ($), variable names, and sub-expressions. |
| Loop        | [38;2;92;92;255m | Statements: IF, WHILE, FOR, FOREACH, and so on. |
| LoopControl | [38;2;180;23;158m | Control commands: break, continue, return, and so on. |
| Comment     | [38;2;0;128;0m | Single (#) and multi-line commands (<##>) |
| Equal       | [90m | The algebraic equal symbol (=) used in variable assignment. |
| Parameter   | [90m | The dash (-) denoting a parameter, and the parameter name. |
| Quote       | [36m | Text in single ('') or double ("") quotes. Here-strings do not work! |
| Command     | [38;2;249;241;165m | Cmdlet names, as identified by approved verb format (verb-noun). |
| DataType    | [38;5;128m | Data types, including classes and enums, inside square brackets ([]). |
| Default     | [37m | All other text. |

![image](https://github.com/user-attachments/assets/648fd998-b525-4123-8ef4-a03efb972bcf)

# Syntax

```powershell
Set-DemoColor [-ColorName <DemoHighlightColor>] [-AsciiColor <String>] [-Update <Switch>]
```

# Examples

## Example 1

```powershell
Set-DemoColor -ColorName Variable -AsciiColor "`e[38;5;10m"
```
Updates the Variable color to the 8-bit color code 10 (Bright Green). This does not trigger reprocessing of the demo lines.

## Example 2

```powershell
Set-DemoColor -ColorName DataType -AsciiColor "`e[38;2;119;41;83m" -Update
```
Updates the DataType color to the 24-bit color code to 125-80-157 (Canonical aubergine (Ubuntu purple)). The -Update parameter triggers reprocessing of the demo lines based on the new color(s).

# Parameters


## -AsciiColor 

The color to change using ASCII/ANSI escape sequences. The sequence must be in 3-/4-bit, 8-bit, or 24-bit formats. Only foreground colors are accepted.

See: https://en.wikipedia.org/wiki/ANSI_escape_code#Colors

```yaml
Type: String
Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```


## -ColorName

The name of the color to change. The following values are accepted:

- Variable
- Loop
- LoopControl
- Comment
- Equal
- Parameter
- Quote
- Command
- DataType
- Default

```yaml
Type: DemoHighlightColor

Required: True 
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```


## -Update 

Causes the demo lines to be reprocessed based on the changed color palette.

```yaml
Type: Switch

Required: False 
Position: 
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```