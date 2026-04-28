1. [Required Technology](#required-technology)
2. [Obtaining the Code](#obtaining-the-code)
3. [Setting up your Environment](#setting-up-your-environment)
4. [Expected Repository Setup](#expected-repository-setup)
5. [How to Run the Project](#how-to-run-the-project)
***

## Required Technology
- Operating Systems: Windows 10/11, macOS
- Packages: npm, pip, scoop, deno
- Language(s): node.js, Python, HTML, typescript

## Obtaining the code
Clone the repository
```ruby
git clone https://github.com/Stormir/cs46x-lock-it.git
cd cs46x-lock-it
```

Contributors should create a contributor branch
```ruby
git checkout -b feature/your-feature-name
```

## Setting up your Environment
This section covers configuration only (not running the project).

### Environment Variables
This project requires a .env file for secure configuration. Request the .env file from a project maintainer

Place it in the root directory (same level as package.json)
Example:
```ruby
cs46x-lock-it/
├── .env
├── package.json
├── src/
```
Do NOT commit .env files to the repository.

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

### Step 5: Verify the Branch
Run the following command in the terminal:
```ruby
git status
```
Confirm the current branch is:
```ruby
feature/auth-compreface
```

### Step 6: Install Dependencies
Install all required project dependencies:
```ruby
npm install
```
### Step 7: Start the Development Server
Start the Vite development server:

```ruby
npm run dev
```

### Step 8: Open the Application
After the server starts, a local URL will appear in the terminal, typically something like:
```ruby
http://localhost:####
```
Open the URL in your browser to view the application.


### Quick Setup (Summary)

```ruby
git clone https://github.com/Stormir/cs46x-lock-it.git
cd cs46x-lock-it
git checkout -b feature/auth-compreface origin/feature/auth-compreface
npm install
npm run dev
```

---

### Troubleshooting

**Node version issues?**:
Ensure you are running Node 18 or newer:
```ruby
node -v
```

**Missing environment variables?**:
If the application fails to run, verify the `.env` file is located in the root project directory

