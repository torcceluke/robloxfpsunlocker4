================================================================================
                    FPS UNLOCKER WEBSITE - README
================================================================================

Thank you for using this professional, modern, responsive multi-page website!

This website is built with HTML, CSS, and JavaScript, featuring a clean design
inspired by modern web standards with custom branding and color palette.

================================================================================
                            FILE STRUCTURE
================================================================================

robloxfpsunlocker.org4/
│
├── index.html          - Home page with hero section and features
├── about.html          - About page with mission, vision, and team info
├── contact.html        - Contact page with Google Form integration
├── download.html       - Download page with download button
├── style.css           - All styling with responsive design
├── script.js           - Interactive features and animations
└── README.txt          - This file

================================================================================
                        HOW TO RUN THE SITE
================================================================================

OPTION 1: Open Directly in Browser
-----------------------------------
1. Navigate to the folder containing these files
2. Double-click on "index.html" to open it in your default browser
3. All other pages are accessible through the navigation menu

OPTION 2: Using a Local Server (Recommended)
---------------------------------------------
For the best experience, use a local development server:

Using Python:
  - Python 3: python -m http.server 8000
  - Python 2: python -m SimpleHTTPServer 8000
  - Then open: http://localhost:8000

Using Node.js (http-server):
  - Install: npm install -g http-server
  - Run: http-server
  - Then open: http://localhost:8080

Using VS Code:
  - Install "Live Server" extension
  - Right-click on index.html and select "Open with Live Server"

================================================================================
                        CUSTOMIZATION GUIDE
================================================================================

1. CHANGING COLORS
------------------
Edit the CSS variables in "style.css" (lines 1-10):

:root {
    --primary-bg: #EDF6FD;      /* Light blue background */
    --secondary-bg: #FFFFFF;     /* White background */
    --accent-color: #FF8080;     /* Coral/pink accent */
    --text-dark: #001A32;        /* Dark blue text */
    --text-light: #4A5568;       /* Gray text */
    --border-color: #E2E8F0;     /* Border color */
    --shadow: rgba(0, 26, 50, 0.1);      /* Shadow effect */
    --shadow-hover: rgba(0, 26, 50, 0.15); /* Hover shadow */
}

Simply change the hex color codes to your preferred colors.

2. REPLACING LINKS
------------------

Google Form Link (contact.html):
  - Line ~95: Find the "btn-form-open" button
  - Replace the href URL with your Google Form URL

GitHub Link (all pages):
  - Search for: https://github.com/isabellagreen968
  - Replace with your GitHub profile URL

Download Link (download.html):
  - Line ~93: Find the "btn-download-large" button
  - Replace: https://robloxfpsunlocker.org/download/
  - With your actual download URL

Official Site Link (index.html):
  - Lines 42 & 228: Replace https://robloxfpsunlocker.org/
  - With your official website URL

3. CHANGING TEXT CONTENT
-------------------------

Site Name:
  - Edit all occurrences of "FPS Unlocker" in all HTML files
  - Also update the logo text in the navigation

Keywords:
  - Current keyword: "rbx fps unlocker" (appears in index.html)
  - To change: Search and replace in index.html
  - Make sure the link stays natural within the content

Hero Section (index.html):
  - Lines 34-45: Edit titles, subtitles, and button text
  - Customize the hero message to match your brand

Footer Information:
  - Lines 190-220 (approximately): Edit footer text
  - Change "Isabella Green" to your name or brand
  - Update copyright year if needed

4. ADDING/REMOVING PAGES
-------------------------

To Add a New Page:
  1. Duplicate any existing HTML file
  2. Update the content inside <main> tags
  3. Add a link in the navigation of all pages:
     <li><a href="newpage.html" class="nav-link">New Page</a></li>

To Remove a Page:
  1. Delete the HTML file
  2. Remove the corresponding navigation link from all pages

5. CUSTOMIZING FONTS
---------------------

Current Font: Poppins (loaded from Google Fonts)

To Change Font:
  1. Visit: https://fonts.google.com/
  2. Select your preferred font
  3. Copy the <link> tag
  4. Replace the font link in all HTML files (in <head> section)
  5. Update font-family in style.css:
     body { font-family: 'YourFont', sans-serif; }

6. MODIFYING NAVIGATION
------------------------

Navigation is in all HTML files (lines 16-34 approximately):
  - To add items: Add <li><a href="...">...</a></li>
  - To remove items: Delete the corresponding <li> element
  - To change order: Rearrange the <li> elements

7. SOCIAL MEDIA LINKS
----------------------

Footer Social Links (all pages):
  - GitHub: Already linked to isabellagreen968
  - Twitter: Replace "#" with your Twitter URL
  - Discord: Replace "#" with your Discord invite URL

To Add More Social Icons:
  1. Visit: https://fontawesome.com/icons
  2. Find your desired icon
  3. Copy the icon class (e.g., "fab fa-instagram")
  4. Add to footer:
     <a href="YOUR_URL" aria-label="Platform">
         <i class="fab fa-YOUR-ICON"></i>
     </a>

8. ADJUSTING RESPONSIVE BREAKPOINTS
------------------------------------

In style.css (bottom section):
  - @media (max-width: 968px) - Tablet and small laptop
  - @media (max-width: 640px) - Mobile devices

Modify these pixel values to adjust when the layout changes.

================================================================================
                        TECHNICAL FEATURES
================================================================================

✓ Fully responsive design (mobile, tablet, desktop)
✓ Modern CSS with flexbox and grid layouts
✓ Smooth scroll animations
✓ Mobile-friendly navigation menu
✓ Interactive button effects (ripple effect)
✓ Scroll-based element animations
✓ Optimized performance with IntersectionObserver
✓ SEO-friendly semantic HTML
✓ Accessibility features (aria-labels)
✓ Cross-browser compatible
✓ Font Awesome icons integrated

================================================================================
                        BROWSER COMPATIBILITY
================================================================================

Tested and working on:
  ✓ Google Chrome (latest)
  ✓ Mozilla Firefox (latest)
  ✓ Microsoft Edge (latest)
  ✓ Safari (latest)
  ✓ Opera (latest)

Mobile browsers:
  ✓ Chrome Mobile
  ✓ Safari iOS
  ✓ Samsung Internet

================================================================================
                        TROUBLESHOOTING
================================================================================

Problem: Navigation menu not working on mobile
Solution: Ensure script.js is properly linked in all HTML files

Problem: Animations not playing
Solution: Clear browser cache and reload the page

Problem: Colors not displaying correctly
Solution: Check if CSS file is properly linked in HTML files

Problem: Icons not showing
Solution: Check internet connection (Font Awesome loads from CDN)

Problem: Google Form button not working
Solution: Verify the Google Form URL is correct and accessible

================================================================================
                        DEPLOYMENT TIPS
================================================================================

GitHub Pages:
  1. Create a repository on GitHub
  2. Upload all files
  3. Go to Settings > Pages
  4. Select main branch and root folder
  5. Your site will be live at: username.github.io/repo-name

Netlify:
  1. Sign up at netlify.com
  2. Drag and drop your folder
  3. Site will be deployed instantly

Vercel:
  1. Sign up at vercel.com
  2. Import your project
  3. Deploy with one click

================================================================================
                        SUPPORT & CREDITS
================================================================================

Design & Development: Isabella Green
GitHub: https://github.com/isabellagreen968

Color Palette:
  - Primary: #EDF6FD (Light Blue)
  - Secondary: #FFFFFF (White)
  - Accent: #FF8080 (Coral)
  - Text: #001A32 (Dark Blue)

Technologies Used:
  - HTML5
  - CSS3 (Flexbox, Grid, Animations)
  - JavaScript (ES6)
  - Font Awesome Icons
  - Google Fonts (Poppins)

================================================================================
                        LICENSE & USAGE
================================================================================

This website template is provided as-is for your use. Feel free to:
  ✓ Customize the design and content
  ✓ Use it for personal or commercial projects
  ✓ Modify the code to fit your needs

Please maintain attribution where appropriate.

================================================================================

For questions or support, visit: https://robloxfpsunlocker.org/

Thank you for using this template! Happy customizing! 🚀

================================================================================
