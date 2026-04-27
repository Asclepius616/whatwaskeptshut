WHAT WAS KEPT SHUT — WEBSITE FILES

Files included:
- index.html: public homepage
- read-chapter-one.html: Chapter One page
- thanks.html: signup confirmation page
- promo.html: unlinked author promo desk
- style.css: shared design

How to publish on Netlify:
1. Create or log into Netlify.
2. Drag the entire what-was-kept-shut-site folder into Netlify Drop.
3. After Netlify gives you a live URL, test index.html, read-chapter-one.html, and the signup form.
4. Do not publicly link to promo.html unless you want readers to see the promo desk.

Important:
- The signup form uses Netlify Forms. It should be detected after the site is deployed.
- The form name is chapter-list. Do not rename it unless you want to create a new Netlify form.
- When you create social media accounts, add links to the footer or navigation later.
- When you get a real cover, add the image file and update the cover/metadata.

Troubleshooting update:
- The signup form now uses action="/thanks.html" because Netlify custom success-page paths should start from the site root.
- If the form is not detected, enable Forms detection in Netlify and redeploy the site.
