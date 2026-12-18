Modern GIS
A short video introducing modern Geographic Information Systems (GIS) and showing how geographic data, maps, applications, and cloud-based services work together to help answer questions.
This video is part of my public GIS development portfolio. The accompanying web page provides a simple, responsive video player that can be viewed directly or embedded in a StoryMap or other web application.
Repository contents
File	Purpose
`index.html`	Responsive HTML5 video player with a `#002033` background.
`Modern GIS.mp4`	Compressed, web-ready video.
`README.md`	Project overview and deployment instructions.
Video specifications
Resolution: 1920 × 1080 (Full HD)
Frame rate: 30 fps
Duration: approximately 3 minutes, 52 seconds
Format: MP4 (H.264 video and AAC audio)
File size: 90.77 MB
Playback: manual start, standard video controls, and fullscreen support
The compressed version retains the original resolution, frame rate, duration, and audio stream. The original master video is maintained separately.
Local viewing
Place the HTML and MP4 files in the same folder, then open `index.html` in a web browser.
The HTML references the video as follows:
```html
<source src="Modern%20GIS.mp4" type="video/mp4">
```
If the video retains its downloaded filename, `Modern_GIS_Compressed.mp4`, update the source reference to match.
Publishing with GitHub Pages
Add both files to the root of the repository and commit them to the `main` branch (or your designated publishing branch).
In the repository settings, open Pages.
Choose Deploy from a branch, select the publishing branch and /(root), then save.
After deployment, open the published URL and test video playback on desktop and mobile.
Note: The video exceeds GitHub's 25 MiB browser upload limit but remains below its 100 MiB regular Git file limit. Use GitHub Desktop or the Git command line to commit and push the MP4 instead of uploading it through the browser.
See GitHub's Pages publishing instructions and file upload limits.
Public development space
This portfolio showcases how I develop, test, and refine GIS components, prototypes, and applications. It is intended for public viewing and does not include personal, protected health, or confidential information.
