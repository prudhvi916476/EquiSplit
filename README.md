# 💸 EquiSplit — Smart & Elegant Bill Splitter

EquiSplit is a premium, client-side web utility designed to simplify sharing bills. Built with a sleek glassmorphic interface, dynamic animations, and multiple split methods, it takes the hassle out of dividing group expenses. 

Whether splitting dinner equally, itemizing complex receipts, or specifying custom shares, EquiSplit handles the math, generates individual UPI payment links, constructs scan-to-pay QR codes, and exports clean PDF statements.

---

## ✨ Features

*   **3 Split Modes**:
    *   **Equal Split**: Divide the total bill, taxes, and tips equally.
    *   **Itemized Split**: Add items/dishes and assign which people shared them.
    *   **Custom Split**: Set precise custom shares for each person and easily distribute remainder amounts.
*   **Smart Rounding**: Round individual shares up to the nearest rupee, with residual amounts automatically compiled back into the tip pool to ensure no fraction of money is lost.
*   **UPI Integration**: Input a UPI ID to instantly generate customized deep links for payment.
*   **Per-Person QR Codes**: Generates dynamic on-the-fly QR codes for each participant to make mobile scan-to-pay seamless.
*   **PDF Export**: Download detailed invoices containing summaries, subtotal/tax/tip breakdowns, and scan-to-pay QR codes for each person.
*   **Splits History**: Keeps a rolling history of your last 20 splits locally on your browser.
*   **Animated Theme Engine**: Swap between a bright, elegant light mode and a deep, neon-glowing dark mode with smooth GSAP transitions.

---

## 🛠️ Technology Stack

*   **Frontend Structure**: Semantic HTML5.
*   **Styling**: Vanilla CSS3 Custom Variables + Tailwind CSS (loaded via CDN) for responsive utility design.
*   **Animations**: GreenSock Animation Platform (GSAP) for hardware-accelerated entrance cascades and smooth interactive scaling.
*   **Icons**: Lucide Icons.
*   **Libraries**:
    *   [QRCode.js](https://github.com/soldair/node-qrcode) (via CDN) for dynamic QR code rendering on canvas.
    *   [jsPDF](https://github.com/parallax/jsPDF) (via CDN) for PDF document compiling and export.

---

## 🚀 How to Run Locally

Since EquiSplit is a client-side application, it has **zero backend dependencies** and runs directly in the browser.

1.  Clone the repository or download the files.
2.  Open `index.html` directly in any modern web browser:
    *   Double-click the `index.html` file, or
    *   Serve it using a simple HTTP server:
        ```bash
        # Python 3
        python -m http.server 8000
        
        # Node.js
        npx serve .
        ```
3.  Access the app in your browser at `http://localhost:8000`.

---

## 🌐 Deploy to GitHub Pages

Because EquiSplit is a static single-page app, it is perfectly suited for free hosting on GitHub Pages:

1.  Create a new repository on GitHub.
2.  Push this project to your repository:
    ```bash
    git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
    git branch -M main
    git push -u origin main
    ```
3.  Go to your repository settings on GitHub.
4.  Navigate to the **Pages** tab on the left sidebar.
5.  Under **Build and deployment**, select **Deploy from a branch**.
6.  Select the `main` branch and `/ (root)` folder, then click **Save**.
7.  Within a few minutes, your app will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
