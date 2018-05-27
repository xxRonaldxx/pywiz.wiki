pywiz - Quickly creates a wizard for any step by step process that is difficult or error prone.  I started out using message boxes to create pop ups as a guide for updating several complex Excel spreadsheets.  The problem was, I needed to drag the msg box out of the way each time as it was popping up on top of the spreadsheet.  I use Anaconda and it comes bundled with PyQt5, so I started playing with some of the QWizard example code.   

I'm sorting through an issue with import pywiz.  As long as the pywiz.py module is included in the same directory as example.py then it works.  When I try to install as a package using >pip install pywiz, then the import pywiz fails...

to see it work, copy example.py and pywiz.py into the same directory and do a pip install pyqt5 if you don't have anaconda.
The do a python example.py
