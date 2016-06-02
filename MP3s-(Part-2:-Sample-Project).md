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

Interesting note: any file that does not have the fields in the above command -- say, podcasts or audiobooks or videos -- will not be included in the output.

## Clean Your Library Data
This is where we go supernerd. [OpenRefine](https://github.com/OpenRefine/OpenRefine) is a wonderful open-source tool that will do a lot of data cleaning tasks in a GUI that are usually done with scripts. Change all of the song titles and artists from lower-case to sentence-case text? Done. Bulk change a certain artist to something else? Done.

But what's really cool about OpenRefine is that it handles data cleaning that requires human intervention -- say, collapsing several misspelled or mistyped artist names to a single instance or spelling.

If you want to get a handle on OpenRefine, please feel free to refer to another project of mine, [Grateful Data](https://github.com/scottythered/gratefuldata/wiki/About-Refine); that project's wiki provides a fairly quick-but-comprehensive overview of how to set up OpenRefine and what it can do for you. For now, I'm going to assume you've read some of that piece to get you started with the app.

Fire up Refine and load your converted CSV library data.

![x](https://c3.staticflickr.com/8/7606/26809125474_079281088d_z.jpg)

I don't know about you, but my library's artist names are especially susceptible to misidentification. Let's pull a text facet on that column, and start a cluster.

![x](https://c2.staticflickr.com/8/7469/27346169511_95ff2c32aa_o.png)

![x](https://c2.staticflickr.com/8/7641/27319380662_168d9b562a_o.png)

Right away, there are a couple problem names. There will be even more when I dig deeper into my cleaning.

![x](https://c2.staticflickr.com/8/7185/27383608886_243e491950_o.png)

When all is said and doen with cleaning, I've only touched the artist names in my CSV data. So, we'll go ahead and get rid of everything but the pathway to the file and the artist info, and export as a new CSV.

![x](https://c2.staticflickr.com/8/7302/26809125384_b1d220e7d1_o.png)

![x](https://c2.staticflickr.com/8/7338/26809125404_fc9acc35ca_o.png)

## Embed Your Clean Data
Now we can go back to our standard Mutagen script and modify it to do what we want. This can be done by A) editing the CSV file to match the pre-written script or B) modifying the script so that we don't have to change the CSV file. In either case...

1 The script needs to be modified to reflect the name of the new CSV file.
2 The script needs to be modified to reflect calling and changing only the artist names tag [TPE1] in the CSV file.
3 The column headers in the CSV and the named variables in the script must match, and must be in the same order.

In support of this, I opted to change the names of the headers in the CSV file, but not change their order. This is what my script looks like:

    import csv
    from mutagen.id3 import ID3, TPE1,
    csvfile = open('[filename].csv') 
    reader = csv.reader(csvfile)
    next(reader)
    for artist, songFile in reader:
        audio = ID3(songFile, v2_version=3)
        audio.add(TPE1(encoding=3, text=artist))
        audio.save(v2_version=3)

One obvious but needs-to-be stated point: this script is going update EVERY one of the artist tags in all of my files, not just the ones that were updated. If you wanted to limit it to just updated files, there are a few more steps in Refine before outputting the CSV file.

## Witness the Fruits of Your Labor
iTunes isn't always quick ont he upkeep. You'll need to do a few things before the app will register your changes in the actual library/

### OS X
Fire up whatever script/code editor you use (which could be just TextEdit) and paste the following code:

    tell application "iTunes"
    refresh selection
    end tell

Save this as a script in: /Library/iTunes/Scripts/Refresh.scpt (Create the Scripts directory if it doesn't already exist.)

Fire up iTunes and you should see a Scripts menu (an icon of a scroll) just left of Help. The "Refresh" item on that menu will force the app to re-read the tags for all tracks you select. So, select all items in your 

### Windows
Funny enough, in Windows, ctrl + I will do the same thing.