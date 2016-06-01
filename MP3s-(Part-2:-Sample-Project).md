So what's this Chemical Agent thing good for? Well, there are two paths. The first is to take a batch of recently created audio files with minimal metadata, fill in the gaps in a spreadsheet, and overlay it with the scripts. That can be done almost comically easy.

The other is to revamp an existing block of data -- say, like an iTunes library. So let's do that.

## Export Your Library Metadata

File -> Library -> Export Library

## Clean Your Library Data

With OpenRefine.

## Embed Your Clean Data

With scripts.

## Witness the Fruits of Your Labor

OS X: Fire up Script Editor (which is under Applications/AppleScript, but it will work with TextEdit). Paste the following code, then save as a Script called /Library/iTunes/Scripts/Refresh.scpt (create the Scripts directory if it doesn't already exist).

    tell application "iTunes"
    refresh selection
    end tell

Now, inside iTunes, you should see a Scripts menu (an icon of a scroll, just left of Help). The "Refresh" item on that menu will force it to re-read the tags for all tracks that you have selected.

WINDOWS: ctrl + select all & ctrl + I. this will update instantly.