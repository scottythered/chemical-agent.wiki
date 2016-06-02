So what's this Chemical Agent thing good for? Well, there are two paths. The first is to take a batch of recently created audio files with minimal metadata, fill in the gaps in a spreadsheet, and overlay it with the scripts. That can be done almost comically easy.

The other is to revamp an existing block of data -- say, like an iTunes library. So let's do that.

## Export Your Library Metadata
This is the easy part. All you have to do is select *File > Library > Export Library*. The result is a highly structured XML file. Here is an example from my own library:

	<key>3989</key>
	<dict>
		<key>Track ID</key><integer>3989</integer>
		<key>Name</key><string>I'd Love Just Once to See You</string>
		<key>Artist</key><string>Beach Boys</string>
		<key>Kind</key><string>AAC audio file</string>
		<key>Size</key><integer>1631921</integer>
		<key>Total Time</key><integer>106299</integer>
		<key>Date Modified</key><date>2015-10-26T11:33:29Z</date>
		<key>Date Added</key><date>2012-05-29T00:14:19Z</date>
		<key>Bit Rate</key><integer>121</integer>
		<key>Sample Rate</key><integer>44100</integer>
		<key>Play Count</key><integer>10</integer>
		<key>Play Date</key><integer>3538125282</integer>
		<key>Play Date UTC</key><date>2016-02-12T18:34:42Z</date>
		<key>Skip Count</key><integer>3</integer>
		<key>Skip Date</key><date>2015-12-30T23:22:30Z</date>
		<key>Persistent ID</key><string>BE5B34D3AF6A946A</string>
		<key>Track Type</key><string>File</string>
		<key>Location</key><string>file://localhost/[...]</string>
		<key>File Folder Count</key><integer>4</integer>
		<key>Library Folder Count</key><integer>2</integer>
	</dict>

One could write a simple program to parse the XML to rip out whatever fields we want, but luckily, (many) someones have already done that for us. My favorite is a command line program called [itunes_csv](https://github.com/andyw8/itunes_csv) that is simple and lightweight. After installing, point it at your Library XML and tell it what you want to output. Here's what I've done:

    itunes_csv -f number,name,artist,album,location -p [path to linbrary] > library.csv

## Clean Your Library Data
This is where we go supernerd. [OpenRefine](https://github.com/OpenRefine/OpenRefine) is a wonderful open-source tool that will do a lot of data cleaning tasks in a GUI that are usually done with scripts. Change all of the song titles and artists from lower-case to sentence-case text? Done. Bulk change a certain artist to something else? Done.

But what's really cool about OpenRefine is that it handles data cleaning that requires human intervention -- say, collapsing several misspelled or mistyped artist names to a single instance or spelling.

If you want to get a handle on OpenRefine, please feel free to refer to another project of mine, [Grateful Data](https://github.com/scottythered/gratefuldata/wiki/About-Refine); that project's wiki provides a fairly quick-but-comprehensive overview of how to set up OpenRefine and what it can do for you. For now, I'm going to assume you've read some of that piece to get you started with the app.

Fire up Refine and load your converted CSV library data.

![x](https://c3.staticflickr.com/8/7606/26809125474_079281088d_z.jpg)

## Embed Your Clean Data

With scripts.

## Witness the Fruits of Your Labor

OS X: Fire up Script Editor (which is under Applications/AppleScript, but it will work with TextEdit). Paste the following code, then save as a Script called /Library/iTunes/Scripts/Refresh.scpt (create the Scripts directory if it doesn't already exist).

    tell application "iTunes"
    refresh selection
    end tell

Now, inside iTunes, you should see a Scripts menu (an icon of a scroll, just left of Help). The "Refresh" item on that menu will force it to re-read the tags for all tracks that you have selected.

WINDOWS: ctrl + select all & ctrl + I. this will update instantly.