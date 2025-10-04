

⚡ Crypto Dashboard (Demo)

> **Disclaimer:**  
> This project is a **demo dashboard** created **strictly for educational and portfolio purposes**.  
> It is **not affiliated with Tesla, nor any financial institution or exchange**.  
> The design inspiration is drawn from clean, futuristic dashboards, but **all content here is non-commercial**.

---

## 🚀 Project Overview

The **Crypto Dashboard** is a front-end demo project built using **HTML, CSS, JavaScript**, and **Google Sheets JSON integration**.  
It provides a lightweight, interactive interface for displaying crypto asset data in a visually appealing Tesla-inspired style.

This project demonstrates:
- A responsive UI with clean modern design
- Integration with Google Sheets (JSON endpoint) for dynamic data
- Interactive charts and data cards
- Simple, lightweight deployment without a backend

---

## 🧠 Tech Stack

- **HTML5** – Structure and layout  
- **CSS3** – Styling, responsive design, animations  
- **JavaScript (ES6)** – Logic, DOM manipulation, API calls  
- **Google Sheets JSON API** – Used as a lightweight data source  

---

## 📂 Folder Structure



Crypto-Dashboard/
│
├── index.html              # Landing page
├── dashboard.html          # Main dashboard view
├── css/
│   ├── style.css           # Core styles
│   └── animations.css      # (Optional) transition effects
├── js/
│   ├── main.js             # Dashboard logic
│   └── sheets.js           # Google Sheets JSON integration
├── data/
│   └── crypto.json         # Local sample dataset
├── assets/
│   ├── images/             # Icons and illustrations
│   └── logos/              # Placeholder branding
└── README.md

````


## ⚙️ Setup & Walkthrough

1. **Clone the repository**  
   ```bash
   git clone https://github.com/The-Geek-dev/Crypto-Dashboard.git
   cd Crypto-Dashboard
````

2. **Open in browser**

   * Simply open `index.html` in your browser
   * For best results, run a local server:

     ```bash
     npx serve
     ```

     (Requires [Node.js](https://nodejs.org))

3. **Google Sheets JSON Integration**

   * In Google Sheets: `File > Share > Publish to the web`
   * Copy the sheet ID and convert to JSON:

     ```
     https://spreadsheets.google.com/feeds/list/<SHEET_ID>/od6/public/values?alt=json
     ```
   * Paste this URL into `/js/sheets.js` at the designated spot.

---

## 🎨 Customization

* Update `/css/style.css` to change the theme
* Replace demo data in `/data/crypto.json` with your own
* Swap out images and logos in `/assets/`
* Modify `main.js` to adjust dashboard behavior

---

## 📜 License

This project is licensed under the **MIT License**.
You are free to use, modify, and share it with attribution.

---

👨‍💻 **Author:** Austine-E
🔗 **GitHub:** [@The-Geek-dev](https://github.com/The-Geek-dev)

---

```

---

