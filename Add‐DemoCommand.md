# Description

Adds a command to the demo. [Initialize-Demo](https://github.com/JamesKehr/libDemo/wiki/Initialize%E2%80%90Demo) must be run before executing this command!

As many commands can be added to the demo as needed. A prompt is provided at the end of each demo command allowing the user to go to the next demo or go back to the previous demo.

There are three types of supported demos: Command, Segment, and File.

The Command and Segment demo types use Invoke-Command to execute the entire command set. The File type uses pwsh.exe to run the script in the same window as the demo.

## Command
  - A single command, or set of commands, which can be presented on a single console window.
  - Use this for simple demos.
  - Line numbers are Disabled by default.

## Segment
  - Used for more complex sets of command which do not fit in a single console window.
  - The commands are broken into segments used for presentation purposes.
  - All segments are executed together as a single command set.
  - Line numbers are Enabled by default.

## File
  - libDemo will accept a PS1 or PSM1 file.
  - The file can be optionally segmented by adding a separator line to the file.
    - The separator line MUST be the only non-whitespace on the line.
    - The separator line is:

```powershell
<###DEMO-BREAK###>
```

  - The script is executed using pwsh.exe in the same window/console/terminal as the demo.
  - The pwsh.exe arguments are: "-NoProfile -NoProfileLoadTime -NoLogo -ep Bypass -wd `"$($this.DemoFile.DirectoryName)`" -File `".\$($this.DemoFile.Name)`""
  - Line numbers are Enabled by default.

# Parameters

## Command

```
Add‐DemoCommand [-Command <String>] [-Comment <String>] [-DisableLineNumbers <Switch>]
```

## Segment

```
Add‐DemoCommand [-Segment <String[]>] [-Comment <String>] [-DisableLineNumbers <Switch>]
```

## File

```
Add‐DemoCommand [-File (<String>|<System.IO.FileInfo>)] [-Comment <String>] [-DisableLineNumbers <Switch>]
```

# Examples

## Example 1: Command

```powershell
$command = @'
Get-Process | Where-Object Name -eq "pwsh"
#
# the same as:
# Get-Process | ForEach-Object { if ($_.Name -eq "pwsh") { $PSItem } }
#
# But easier to type...
'@
Add-DemoCommand -Command $command -Comment 'Command-type demo. No animations or fancy scrolling.'
```

Adds a Command type demo.

## Example 2: Segment

```powershell
$command1 = @'
class FunnyMath {
   [int]
   $Num1

   [int]
   $Num2

   FunnyMath($n1, $n2) {
      $this.Num1 = $this.ValidateInteger($n1)
      $this.Num2 = $this.ValidateInteger($n2)
   }

'@

$command2 = @'
   [int]
   ValidateInteger($num) {
      [int]$pNum = 0

      # TryParse returns true when parsing is successful, false when it fails.
      if ( -NOT [int]::TryParse($num, [ref]$pNum) ) {
         throw "$num is not an integer."
      }

      return $pNum
   }

'@

$command3 = @'
   [int]Add() {
      return ($this.Num1 + $this.Num2)
   }

   [int]Subtract() {
      return ($this.Num1 - $this.Num2)
   }

   [int]Multiply() {
      if (($this.Num1 -eq 6 -and $this.Num2 -eq 9) -or
           ($this.Num1 -eq 9 -and $this.Num2 -eq 6) ) {
         return 42
      }
      return ($this.Num1 * $this.Num2)
   }

   [int]Divide() {
      return ($this.Num1 / $this.Num2)
   }
}
'@

$command4 = @'
$e4 = [FunnyMath]::new(42,6)
Write-Host "Add: $($e4.Add())"
Write-Host "Subtract: $($e4.Subtract())"
Write-Host "Divide: $($e4.Divide())"

$e4_2 = [FunnyMath]::new(9,6)
Write-Host "Multiply: $($e4_2.Multiply())"
'@
[string[]]$command = $command1, $command2, $command3, $command4 
Add-DemoCommand -Segment $command -Comment 'A Segment-type example. Command in many parts but run as a single command.'
```
Adds a demo command split into four segments. Each segment is demoed independently, but the demo is executed as a single scriptblock.

## Example 3: File

```powershell
$file = Get-Item "$PSScriptRoot\Start-MyFirstScript.ps1"
Add-DemoCommand -File $file -Comment "A File-type example. The file is auto-segmented and presented."
```

Uses a PS1 file to as the source of the demo. libDemo automatically segments the file, based on the separator line, and presents in the discovered segments. The file is executed by pwsh.exe when the presentation portion is completed.

# Parameters

## -Command

Adds a demo where the commands can be contained inside a single console window.

```yaml
Type: String
Parameter Sets: Command
Aliases: 

Required: False 
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

## Comment

Adds a persistent comment line to the top of the demo.

```yaml
Type: String
Parameter Sets: Command, File, Segment
Aliases: 

Required: False 
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```
## DisableLineNumbers

Disables line numbers in the demo. By default, the Command type disables line numbers, the Segment and File types enable line numbers.

```yaml
Type: Switch
Parameter Sets: Command, File, Segment
Aliases: 

Required: False 
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

## File

Uses a script file to create the demo presentation. The file extension must be ps1 or psm1.

```yaml
Type: String or System.IO.FileInfo
Parameter Sets: File
Aliases: 

Required: False 
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

## Segment

Adds a demo where the commands cannot be contained into a single console window. The entire command set must be broken up into a string array ([string[]]).

```yaml
Type: String[]
Parameter Sets: Segment
Aliases: 

Required: False 
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```



