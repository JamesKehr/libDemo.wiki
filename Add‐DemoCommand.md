# Description

Adds a command to the demo. [Initialize-Demo](https://github.com/JamesKehr/libDemo/wiki/Initialize%E2%80%90Demo) must be run before executing this command!

There are three types of supported demos: Command, Segment, and File.

The Command and Segment demo types use Invoke-Command to execute the entire command set. The File type uses pwsh.exe to run the script in the same window as the demo.

## Command
  - A single command, or set of commands, which can be presented on a single console window.
  - Use this for simple demos.

## Segment
  - Used for more complex sets of command which do not fit in a single console window.
  - The commands are broken into segments used for presentation purposes.
  - All segments are executed together as a single command set.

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

# Parameters

## Command


