## Purpose
This guide is intended to get you up and running with AudioShell if you've never used PowerShell before. For a more comprehensive introduction, visit <http://technet.microsoft.com/en-ca/scriptcenter/powershell.aspx> and watch some of the webcasts.

## Introduction
PowerShell is the new command line and scripting environment for Windows. Traditional console applications simply read and/or write text to and from the console. PowerShell works with objects instead of text, and instead of executables like _lame.exe_, it uses **cmdlets**, like _Get-AudioShell_.

## Cmdlets
Cmdlets are easier to learn than executables, because they behave consistently no matter who developed them.

In the console world, there are dozens of different ways to specify options, even for just getting help (--help, -h, -?, /?). In PowerShell, you can always get help for a cmdlet by using another cmdlet: _Get-Help_.

Cmdlets are always named with a verb-noun pair. In AudioShell, the noun always begins with **Audio**. So if you want to get something audio-related, type _Get-Audio_ and then hit tab to cycle through the available options.

Cmdlet parameters are always specified using the same syntax. For example: _Get-AudioFile -Path "<path_to_file>"_ sets the Path parameter. Often, one or parameter names are considered "default" and can be omitted. So _Get-AudioFile "<path_to_file>"_ also works just fine. Some parameters are simply switches, so no value needs to be provided. The _Export-AudioFile_ -Replace_ switch is an example.

## Objects
Because PowerShell works with objects, you're typically sending objects from one cmdlet to another. In AudioShell, those objects are usually of the class **AudioFile**. An **AudioFile** object has properties, like a **FileInfo** object (itself containing properties like the file name), an **AudioInfo** object (containing useful stuff like the bitrate and sample rate) and a Metadata object (containing tags like the artist and title). 

Objects can also have methods on them, like **SaveMetadata**. In fact, all the _Save-Metadata_ cmdlet really does is call the provided AudioFile's own **SaveMetadata** method.

If you send an object to the console, you do get text, but that's because PowerShell calls the object's **ToString** method by default when displaying it.

## Pipes
Usually you'll work with AudioShell by getting some AudioFiles, then "piping" them into one or more other cmdlets for processing. This is indicated by using the | (pipe) character. It says, "take this cmdlet's output, and use it as input for the next one."

Sometimes a cmdlet doesn't provide output, at least by default. For example, the _Measure-AudioFile_ cmdlet adds ReplayGain metadata to the input AudioFile object. It doesn't actually output anything. If you want to then save the changes to disk, you can use the -PassThru switch along with a pipe. For example: _Get-AudioFile "input.flac" | Measure-AudioFile "ReplayGain" -PassThru | Save-Metadata_.

You aren't limited to working with files one at a time. PowerShell is smart enough to deal with whole lists of objects. Instead of the above example, you could use _Get-AudioFile "*.flac" | Measure-AudioFile "ReplayGain" -PassThru | Save-Metadata_. In fact, AudioShell will process these files concurrently using multiple threads, and calculate the album ReplayGain value as well.

## ForEach-Object
In some advanced scenarios, you might want to loop through a whole directory tree, and process each directory as a separate album. For that, you can use a combination of the **Get-ChildItem** cmdlet (which supports recursive searches) and the **ForEach-Object** cmdlet.