## Required Technology
- Operating Systems: Windows 10/11, macOS
- Packages: npm, pip, scoop, deno
- Language(s): node.js, Python, HTML, typescript

## Obtaining the code
Clone the repository
> git clone https://github.com/Stormir/cs46x-lock-it.git
> <br>cd cs46x-lock-it

Contributors should create a contributor branch
> git checkout -b feature/your-feature-name

## Setting up your Environment
COMING SOON 

## Expected Repository Setup
COMING SOON

## How to Run the Project
### Locally ran UI (as of March 2010)
Stormi’s user interface is built using **React** and **Vite**. Follow the steps below to set up and run the application locally.
### Prerequisites

Before starting, make sure you have the following installed:

- **Git**
- **Node.js (v18 or newer recommended)**
- **npm** (comes with Node.js)
- An IDE such as **VS Code**

You can verify installations with:

```ruby
bash
node -v
npm -v
git --version
```
### Step 1: Clone the Repository

Open a terminal and clone the project repository:
```ruby
git clone https://github.com/Stormir/cs46x-lock-it.git
```
Move into the project directory:
```ruby
cd cs46x-lock-it
```

### Step 2: Checkout the CompreFace Authentication Branch

Switch to the branch that contains the CompreFace authentication implementation.
```ruby
git checkout feature/auth-compreface
```
If the branch does not exist locally, create it from the remote branch:
```ruby
git checkout -b feature/auth-compreface origin/feature/auth-compreface
```

### Step 3: Download the Environment File (.env)
**For security purposes, the .env.local file is only accessible for moderators/project partners. Please reach out if you need assistance in accessing/obtaining a key/the official .env file**

Place the `.env` file in the root folder of the project, which is the same folder containing `package.json`.
Example structure:

```
cs46x-lock-it
│
├── .env
├── package.json
├── vite.config.js
├── src
└── README.md
```
### Step 4: Open the Project in Your IDE

Open the `cs46x-lock-it` folder using your preferred IDE (scuh as VS Code**).
---

### Step 5: Verify the Active Branch

Run the following command in the terminal:

```bash
git status
```

Confirm the current branch is:

```
feature/auth-compreface
```

---

### Step 6: Install Dependencies

Install all required project dependencies:

```bash
npm install
```

---

### Step 7: Start the Development Server

Start the Vite development server:

```bash
npm run dev
```

---

### Step 8: Open the Application

After the server starts, a local URL will appear in the terminal, typically:

```
http://localhost:5173
```

Open the URL in your browser to view the application.

---

### Quick Setup (Summary)

```bash
git clone https://github.com/Stormir/cs46x-lock-it.git
cd cs46x-lock-it
git checkout -b feature/auth-compreface origin/feature/auth-compreface
npm install
npm run dev
```

---

### Troubleshooting

**Node version issues**

Ensure you are running Node 18 or newer:

```bash
node -v
```

---

**Missing environment variables**

If the application fails to run, verify the `.env` file is located in the **root project directory**.

---

**Dependency errors**

If dependencies fail to install:

```bash
rm -rf node_modules
npm install
```

