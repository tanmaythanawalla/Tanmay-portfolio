YOUR PORTFOLIO WEBSITE

What's in this folder
- index.html is the home page. work.html is the spider diagram. Each case study has its own page.
- style.css holds the colours, fonts, layout and animations.
- images/ holds every picture and the Tinny fold video.
- files/ holds the PDFs the pages link to (rugby synthesis board, rugby recommendations,
  V&A analysis board, Tinny portfolio).
- fonts/ holds Plus Jakarta Sans, so the site doesn't rely on Google.

Still to add
- Your CV. Save it as files/cv.pdf, then in index.html add this next to the LinkedIn link:
  <a href="files/cv.pdf" target="_blank">CV</a>
- To swap your photo later, save the new one over images/my-photo.jpg (portrait, roughly 4:5).
- To update the Tinny portfolio later, save it over files/tinny-portfolio.pdf.

Checking it before it goes live
Double-click index.html to open it in your browser. Click through every page and link,
and resize the window narrow to see the phone layout.

Changing words
Open any .html file in a text editor (VS Code, or TextEdit in plain text mode),
find the sentence, change it and save. Keep the file names the same.

Putting it online with Vercel (free)
1. Unzip this folder.
2. Go to vercel.com/drop and sign up (or log in) first.
3. Drag the whole folder, or the zip, onto the page.
4. Name the project tanmay-thanawalla and press Deploy. Your link will be
   something like tanmay-thanawalla.vercel.app.

Updating it later
Each drop on vercel.com/drop makes a brand new project, so for updates either:
- Easiest long term: put this folder in a GitHub repository, then in Vercel choose
  Add New > Project and import that repository. After that, every change you upload
  to GitHub goes live by itself.
- Or drop the updated folder as a new project, then move your domain or name across
  in the project settings and delete the old one.

Optional: buy a domain (around 10 pounds a year) and connect it in the project's
Domains settings.
