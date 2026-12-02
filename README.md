📱 ScanDine: QR Menu, Bill & Feedback

A mobile-first restaurant web app. Guests scan a QR code at their table, browse the menu, place an order, view their bill with GST, pay, and leave feedback. The owner gets a simple dashboard to manage the menu, track orders, read reviews, and print table QR codes.

Built with plain HTML, CSS and JavaScript, in a single file with no build step.

✨ Features
For guests
Browse the menu by category (Starters, Mains, Breads, Drinks, Dessert)
Veg / non-veg indicators and "Sold out" labels
Add items to a cart and place an order with one tap
Auto-generated bill with subtotal, 5% GST and total
Payment screen with UPI, Card, or Pay at counter (demo only)
5-star rating and written feedback form
Table-aware: scanning #t3 opens the menu for Table 3
For the owner (PIN-protected dashboard)
Edit menu: change prices, mark items in/out of stock, add or delete items
Orders: see all orders, payment status, revenue collected, and mark cash orders as paid
Reviews: average rating and all customer feedback
QR codes: generate and print a QR code for each table (1–30 tables)
🛠️ Tech stack
HTML5, CSS3, JavaScript
qrcodejs for QR generation
Google Fonts (Outfit, Rozha One)
Responsive layout with automatic light/dark mode
🚀 Getting started
Clone the repo
bash
git clone https://github.com/<kumkumgngwr-wq>/scandine.git
cd scandine
Rename or keep the main file as index.html
Open it in a browser, or serve it locally:
bash
python -m http.server 8000

Then visit http://localhost:8000

Deploy for free
GitHub Pages: Settings → Pages → Deploy from branch → main
Netlify Drop: drag the folder onto app.netlify.com/drop

Once deployed, open the Owner → QR codes tab to generate QR codes that point to your live link, then print them for your tables.

🔐 Owner login

The demo PIN is 1234. See the notes below before using this for a real restaurant.

⚠️ Demo limitations

This is a learning project and a prototype, not production software.

Payments are simulated. No real money moves. A real build would integrate Razorpay or a UPI gateway.
The owner PIN is checked in the browser, so it is not real security. A real build needs server-side authentication.
There is no backend. Orders, feedback and menu edits are kept in the browser's memory only, so they are not shared between devices and reset on refresh.
🗺️ Roadmap
[ ] Backend and database (Firebase / Supabase) so orders sync to the owner in real time
[ ] Real payment gateway integration
[ ] Secure owner authentication
[ ] Item photos and descriptions
[ ] Installable PWA with offline support

🙌 Author

Built by <KUMKUM> as part of my full stack developer learning journey. Feedback and ideas are welcome!

📄 License

MIT: feel free to learn from it and build on it.
