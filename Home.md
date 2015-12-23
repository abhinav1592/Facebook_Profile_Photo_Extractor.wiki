Welcome to the Facebook_Profile_Photo_Extractor wiki!

Hi! Here I have small script in python to get enlarged profile photo for any user. We just need to supply the URL of the person. Doesn't require facebook API!

How it works?
It fetches the HTML source code for that particular URL and extracts facebook-id from it.
After that we need to just append the URL onto the simple query and use urlib in python to get that image and save that in a local-filename.jpg.

Libraries used:
1. BeautifulSoup 4
2. PIL
3. Requests
4. Tkinter
