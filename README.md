# Zenvia
organized learning FocusFlow 2.0 – Student Productivity Hub
A responsive, phone-friendly static website built with HTML, CSS and vanilla JavaScript.
Features
Student dashboard and task summary
Add, complete and delete tasks
Study session planner
25-minute focus timer
Browser notification permission request
Local study-helper suggestions (demo, not a live AI service)
Admin overview demo page
Responsive mobile and desktop layout
Folder structure
FocusFlow-2.0/
├── index.html
├── admin/
│   └── admin.html
├── pages/
│   ├── planner.html
│   └── tasks.html
├── css/
│   └── style.css
├── js/
│   ├── script.js
│   ├── planner.js
│   └── tasks.js
└── README.md
Run locally
Open index.html in a browser. No build step or package installation is needed.
Publish with GitHub Pages
Create a public GitHub repository named FocusFlow-2.0.
Upload the contents of this folder (not the ZIP file itself).
Open Settings → Pages.
Under Build and deployment, select Deploy from a branch.
Select main and / (root), then Save.
Wait for GitHub Pages to publish the site. Your homepage is https://YOUR-USERNAME.github.io/FocusFlow-2.0/.
Important notes
Data is saved in the current browser using localStorage; it does not sync between devices.
Notifications depend on browser permission and browser support.
The study helper is a local demo with predefined suggestions, not a connected AI model.
The admin page is an informational demo only. It has no authentication or private admin controls.
