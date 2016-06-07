Okay, so you want to make some changes to a collection of MP3s. The first thing you need to familiarize yourself with is the highly structured [ID3 tag format](http://id3.org/id3v2.3.0). What we think of tag or metadata fields are represented by a series of 4-character codes. (For example, the chunk of meta known as an album title is signified with the code *TALB*.)

The basic structure of the [MP3 script](https://github.com/scottythered/chemical-agent/blob/master/MP3-csv.py) looks like this:

    import csv
    from mutagen.id3 import ID3, TRCK, TIT2, TALB, TPE1, TCOP, TYER, TCON
    csvfile = open('test2.csv') 
    reader = csv.reader(csvfile)
    next(reader)
    for trackno, songFile, songTitle, album, artist, year, genre, rights in reader:
        audio = ID3(songFile, v2_version=3)
        audio.add(TRCK(encoding=3, text=trackno))
        audio.add(TIT2(encoding=3, text=songTitle))
        audio.add(TALB(encoding=3, text=album))
        audio.add(TPE1(encoding=3, text=artist))
        audio.add(TCOP(encoding=3, text=rights))
        audio.add(TYER(encoding=3, text=year))
        audio.add(TCON(encoding=3, text=genre))
        audio.save(v2_version=3)

Let's go line by line, shall we?

    import csv
    from mutagen.id3 import ID3, TRCK, TIT2, TALB, TPE1, TCOP, TYER, TCON

These two lines call up the necessary libraries/modules/mechanisms that we'll need to make changes. Note that the second line contains a list of every single ID3 tag that will be changed by the script.

    csvfile = open('test2.csv') 
    reader = csv.reader(csvfile)
    next(reader)

Now the script is telling the computer to open the CSV file where all of our data changes exist. Note the third line here -- we can assume that the CSV file contains a row of headers, so this tells the computer to skip that line.

    for trackno, songFile, songTitle, album, artist, year, genre, rights in reader:

This line is extremely important. Each of the items in that list are the column names in the CSV file, which of course represent chunks of metadata being embedded in our MP3s.

        audio = ID3(songFile, v2_version=3)
        audio.add(TRCK(encoding=3, text=trackno))
        audio.add(TIT2(encoding=3, text=songTitle))
        audio.add(TALB(encoding=3, text=album))
        audio.add(TPE1(encoding=3, text=artist))
        audio.add(TCOP(encoding=3, text=rights))
        audio.add(TYER(encoding=3, text=year))
        audio.add(TCON(encoding=3, text=genre))
        audio.save(v2_version=3)

Here's the meat of the script. Each of those column headers represent a variable, and here is where the script directs which column-header variable goes where. At the end, the file is saved.

Note that the MP3 is being read and saved as ID3 v2.3.0 -- the newest form of the ID3 specification is v2.4.0, but I've found some problems embedding text strings (especially copyright notices) and having them show up. Everything otherwise works perfectly for 2.3.0.

Wanna see this script in action as part of an MP3 cleanup project? [Carry on...](https://github.com/scottythered/chemical-agent/wiki/MP3s-(Part-2:-Sample-Project))