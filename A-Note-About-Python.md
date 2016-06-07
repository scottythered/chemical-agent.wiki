Obviously, the first thing you will need to run these scripts is Python, a powerful object-oriented programming language that's easy for n00bs and seasoned programmers alike to pick up. If you have no experience with Python, [there's a considerable number of places online that will get you up to speed in relatively short order.](https://www.google.com/search?sourceid=chrome-psyapi2&ion=1&espv=2&ie=UTF-8&q=python%20tutorial&oq=python%20tutorial&aqs=chrome..69i57j0l5.2630j0j7)

Mutagen is a Python-oriented *library*, or a bunch of code that provides some generic functionality that can be used for specific applications. Because Python itself wasn't written with the specific intention of updating audio metadata, some wonderful programmers (Joe Wreschnig, Michael Urman, Lukáš Lalinský, Christoph Reiter, Ben Ockmore & others) made a library that would facilitate Python doing just that.

Note that the Python scripts here in the Git have the suffixes **.py**. Once Python is downloaded, files with these suffixes should be recognized as executable Python documents. If you have no experience with Python, you could conceivably

1. Pull down the scripts and the sample meta CSV file to your computer,
2. Update the CSV with your metadata and the paths to your files, and
3. Double click the Python script to have your audio files tagged like magic.

Of course, doing it this way prevents you from getting your hands dirty by changing lots of variables (ie the meta tags you want to add/edit). I always recommend dirtying up them hands.