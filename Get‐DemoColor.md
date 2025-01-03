# Description

Retrieves a demo highlight color, or all colors. The output is a string without the ASCII escape; otherwise, the console would show no output.

# Syntax

## By color

```
Get-DemoColor [-ColorName <DemoHighlightColor>]
```

## All colors

```
Get-DemoColor [-All <Switch>]
```

# Example

## Example 1

```powershell
Get-DemoColor -ColorName Variable
```

Returns the ASCII escape sequence for the Variable color, without the escape character. 

## Example 2

```powershell
Get-DemoColor -All
```

Returns all colors in their respective color.

# Parameters

## -ColorName

The name of the color to change. The following values are accepted:

Variable
Loop
LoopControl
Comment
Equal
Parameter
Quote
Command
DataType
Default

```
Type: DemoHighlightColor

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

## -All

Returns all colors in their respective color.

```
Type: Switch

Required: False 
Position: 
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```