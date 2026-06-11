# 🌸 Bandar's Apology to Darshuu 🌸

A beautifully designed, sincere, and fully interactive apology sanctuary. Built as a responsive client-side React single-page application with modern web techniques. It is optimized to run smoothly on both desktop and mobile devices, and features a secret real-time interaction tracker, background music player, message drawer, and an action monitoring panel.

---

## ✨ Features Built-In

1. **The Core Experience**:
   - 📩 **Interactive Wax Seal Envelope**: A realistic letter-opening visual that unfolds into an emotional handwritten message.
   - 🎨 **Emotion & Heart Accent**: Tender color-shifting transitions, fluid micro-interactions, and floating petal canvas physics.
   - 🍯 **Apology Jar**: Draw custom, heartwarmingly sincere regrets and promises on-demand.
   - 🎟️ **Relationship Vouchers**: Claimable tokens (e.g. Late Night Ice Cream, zero-errand day, snuggly hugs) complete with unique redemption codes.
   - 📊 **Forgiveness Sliders**: Responsive reaction faces and speech prompts that change dynamically in line with how she moves the emotional tension bar.

2. **Arjun's Secret Monitoring Dashboard**:
   - 🛡️ **Admin Panel Access**: Secured behind login credentials (`Name: arjun`, `Pass: 2306`).
   - ⏱️ **Time Spent Tracker**: Real-time timer showing exactly how long she has spent browsing the sanctuary.
   - 🖱️ **Interaction Click-Counters**: Separate counters for music toggles, mutes, envelope openings, drawer drawings, and voucher redemptions.
   - 📑 **Live Activity Feed**: Sincerity logs reflecting every movement—scrolls, button evasions (when she hovers over the escaping "No" button), and slider calibrations.

---

## 🛠️ Opening the Project in VS Code

To work on this repository on your own computer, follow these simple guidelines:

1. **Prerequisites**: Make sure you have [Node.js](https://nodejs.org/) installed on your system (v18 or higher is recommended).
2. **Open the Project Folder**:
   - Open **Visual Studio Code**.
   - Click **File > Open Folder...** (or `Cmd+O` / `Ctrl+O`).
   - Select this root directory containing `package.json`.
3. **Open the Terminal**:
   - Open the integrated terminal in VS Code using the shortcut ``Ctrl+``` (control + backtick) or via the top menu: **Terminal > New Terminal**.

---

## 🚀 Running Locally

Once you have the directory loaded inside Visual Studio Code's terminal, execute the following commands to get started:

```bash
# 1. Install all dependencies defined in package.json
npm install

# 2. Boot up the local developmental hot-reload server
npm run dev
```

The terminal will print a local network address (typically `http://localhost:3000`). Ctrl-click or copy-paste that link inside your browser to see and test your app live!

### Available Scripts

- `npm run dev`: Starts the local dev server.
- `npm run build`: Compiles the React, TypeScript, and Tailwind code into a highly-optimized static folder inside `/dist`.
- `npm run preview`: Launches a local web server to check out the production build.
- `npm run lint`: Triggers TypeScript compiler checks to ensure clean, bug-free codebase state.

---

## 🐙 How to Publish on GitHub

Publishing your work onto GitHub is direct and easy. Here are the step-by-step commands to run in your VS Code terminal:

### Step 1: Initialize Git
If you haven't already initialized this folder as a git repository, run:
```bash
git init
```

### Step 2: Add Files & Commit
Create your first local revision snapshot:
```bash
git add .
git commit -m "feat: implement bandar apology core, trackers, and arjun admin panel"
```

### Step 3: Create a GitHub Repository
1. Go to your [GitHub Account](https://github.com/).
2. Click **New Repository** (plus icon in the top right corner).
3. Set a name (e.g. `bandar-apology`). Keep it **Public** (recommended so you can host it!).
4. **Leave all initialization options unchecked** (do not add a README, gitignore, or license from there since you already have them).
5. Click **Create repository**.

### Step 4: Link and Push
Under the section *"or push an existing repository from the command line"*, copy the commands and paste them inside your VS Code terminal:

```bash
# Replace this URL with your custom repository link!
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
git branch -M main
git push -u origin main
```

---

## 🌐 Deploying the Sanctuary Alive for Her!

Since this web app compiles into complete static files inside `/dist`, you can deploy it for **100% Free** in less than 2 minutes using services like **Vercel**, **Netlify**, or **GitHub Pages**.

### Method A: Deploy with Vercel (Easiest)
1. Go to [vercel.com](https://vercel.com/) and register with your GitHub account.
2. Click **Add New > Project**.
3. Import your newly active `bandar-apology` repository.
4. Keep the framework settings as default (**Vite** is automatically detected).
5. Click **Deploy**. Vercel will give you a stunning live URL to send to her!

### Method B: Deploy with Netlify
1. Log into [netlify.com](https://netlify.com/) via GitHub.
2. Choose **Import from git** and select your repository.
3. Use the build command `npm run build` and publish directory `dist`.
4. Press deploy and get your instant live link!

---

*Made with love and absolute sincerity. May she forgive her favorite Bandar! 🐒❤️*
