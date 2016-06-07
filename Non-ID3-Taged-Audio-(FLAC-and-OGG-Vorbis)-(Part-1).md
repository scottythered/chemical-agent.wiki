The basic structure of [the non-MP3 version of the script](https://github.com/scottythered/chemical-agent/blob/master/MP3-csv.py) is almost exactly the same, but in some places is a little simplified:

    import csv
    from mutagen.flac import FLAC

    csvfile = open('test3.csv')

    reader = csv.reader(csvfile)
    
    next(reader)
    
    for trackno, songFile, songTitle, album, artist, year, genre, rights in reader:
        audio = FLAC(songFile)
        audio["title"] = songTitle
        audio["album"] = album
        audio["artist"] = artist
        audio["tracknumber"] = trackno
        audio["copyright"] = rights
        audio["date"] = year
        audio["genre"] = genre
        audio.save()

Note that unlike the MP3 script, we're not declaring anything except for FLAC -- no ID3 tags are involved, and so we don't have to worry about getting those perfectly right. Rather, Mutagen has a list of general, simplified meta tags for these kinds of files. For helpfulness, I've included most of them below, 99 percent of which do not need much of an explanation.

- acoustid_fingerprint
- acoustid_id
- album
- albumartistsort
- albumsort
- arranger
- artist
- artistsort
- asin
- author
- barcode
- bpm
- catalognumber
- compilation
- composer
- composersort
- conductor
- copyright
- date
- discnumber
- discsubtitle
- encodedby
- genre
- isrc
- language
- length
- lyricist
- media
- mood
- organization
- originaldate
- performer
- releasecountry
- title
- titlesort
- tracknumber
- version
- website
- musicbrainz_albumartistid
- musicbrainz_albumid
- musicbrainz_albumstatus
- musicbrainz_albumtype
- musicbrainz_artistid
- musicbrainz_discid
- musicbrainz_releasegroupid
- musicbrainz_releasetrackid
- musicbrainz_trackid
- musicbrainz_trmid
- musicbrainz_workid
- musicip_fingerprint
- musicip_puid

Just as before, we can use this simple script to [clean up a long list of FLAC files...](https://github.com/scottythered/chemical-agent/wiki/Non-ID3-Taged-Audio-(Part-2:-Sample-Project))