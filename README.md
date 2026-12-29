# GrandStay — Hotel Management System

GrandStay is a premium, responsive hotel management demonstration with two portals in one application: a public Customer Portal and an Admin Hotel Management Portal. It is built with HTML5, CSS3 and Vanilla JavaScript for GitHub Pages.

## Live view

https://kawsarmoral.github.io/Hotel-Management-System/

Special Note: 

                1.Please note that these credentials are for the admin and hotel management portal only 

                2.They are not for general users or
              
## Demo admin login

| Portal | Username | Password |
|---|---|---|
| Hotel Management Portal | `admin` | `GrandStay@2026` |

These are demonstration credentials stored in frontend JavaScript. They are visible to visitors and can be bypassed. Do not use this login to protect real hotel operations or confidential information.

## Customer Portal

- Browse the featured room collection without creating an account.
- Search rooms by city, hotel name or room type.
- View room descriptions, destinations and nightly prices.
- Submit a booking request with guest name, email, phone, dates and guest count.
- Receive a booking reference after submitting a request.
- Look up a reservation using its reference number.
- Use a responsive layout on desktop, tablet and mobile screens.

## Hotel Management Portal

- Admin username and password demo login with an incorrect-credential warning.
- Overview dashboard with room, reservation and status summaries.
- Add and delete room records.
- View reservation requests and confirm or return a request to pending.
- View a guest directory generated from booking requests.
- Export browser data as a JSON backup.
- Restore application data from a JSON backup.

## Technology stack

| Category | Technology | Purpose |
|---|---|---|
| Structure | HTML5 | Application layout and content |
| Styling | CSS3 | Premium responsive interface |
| Programming | Vanilla JavaScript | Application logic and interactions |
| Browser storage | LocalStorage | Save rooms and booking records in the current browser |
| Backup | JSON | Export and restore application data |
| Fonts | Google Fonts | Playfair Display and DM Sans typography |
| Images | Unsplash image URLs | Demonstration room and hotel photography |
| Hosting | GitHub Pages | Publish the static website |

## Project files

```text
GrandStay-Hotel-Management-System/
├── index.html
├── style.css
├── app.js
└── README.md
```

## Getting started

### Requirements

- A modern web browser such as Chrome, Edge, Firefox or Safari.
- No PHP, MySQL, Node.js, package manager or backend server is required.

### Run locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern browser.

### Deploy with GitHub Pages

1. Create a new public repository on GitHub.
2. Upload `index.html`, `style.css`, `app.js` and `README.md` to the repository root.
3. Open the repository's **Settings**.
4. Select **Pages** from the sidebar.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/(root)` folder.
7. Click **Save** and wait for GitHub Pages to publish the site.

## Data storage and important notes

- This edition stores room and booking data in the browser's LocalStorage.
- Data belongs to the current browser profile and device.
- Data is not shared or synchronized between visitors, devices or browsers.
- GitHub Pages provides static website hosting; it does not run this project's backend or provide a central database.
- Clearing browser data can remove saved records. Download JSON backups regularly.
- Room availability and booking requests are demonstration workflows; no live inventory lock or payment processing is connected.
- Hotel photos and web fonts require an internet connection.

## Security notice

The admin username and password are included in client-side JavaScript. Anyone can inspect the source code or bypass the login. This is a visual and functional college demonstration only, not secure authentication. Do not enter real guest personal data, payment information or confidential hotel records. Production use requires a secure backend, server-side authorization, password hashing and a centralized database.

## Project objectives

- Demonstrate a two-portal hotel management workflow.
- Practice responsive frontend development with HTML, CSS and JavaScript.
- Demonstrate room records, booking requests and reservation status management.
- Demonstrate browser-based persistence, JSON backup and restore.
- Provide a static project that can be published through GitHub Pages.

## Future improvements

- Secure server-side admin authentication and role-based staff access.
- Centralized database and real-time synchronization across devices.
- Live room availability and prevention of double bookings.
- Online payment gateway and automated invoices.
- Email and SMS booking confirmations and reminders.
- Multi-language interface and localized date, time and currency settings.
- Advanced analytics, revenue reports and occupancy forecasting.
- Housekeeping, restaurant, maintenance and staff scheduling modules.
- Guest profiles, loyalty program, reviews and customer support.
- Multiple hotel properties and centralized property management.
- Accessibility improvements and automated application testing.

## Developer

- Developer: Kawsar Moral
- GitHub:  https://github.com/kawsarmoral
- Email: kawsherahammad55@gmail.com

## License

This project is provided for educational and demonstration purposes. No specific open-source license has been assigned.

---

Built with care using HTML, CSS and JavaScript.
