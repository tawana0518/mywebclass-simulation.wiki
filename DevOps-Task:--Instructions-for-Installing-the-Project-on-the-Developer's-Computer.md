# Prerequisites
Before you begin, make sure you have the following software installed on your computer:

* GitHub (a code hosting platform for version control and collaboration)
* Git (for version control)
* PyCharm (for writing and running Python code)
* Node.js (which includes npm, for running Playwright Test)

# Installation

1. Clone the project repository from GitHub 
    
   code > SSH > COPY link
    
2. Open PyCharm and create a new project from the cloned repository:

   Click on Get from VCS > Paste cloned SSH link > Clone

3. Install npm

   Open a terminal window in PyCharm (View > Tool Windows > Terminal)

   Type the following command to install npm: npm install

4. Start npm

   Type the following command to start npm: npm start

   Localhost:3000 will begin running in Internet window. 

5. Install playwright

   Type the following command to install playwright: npx install playwright

6. Start Chromium window to begin recording Playwright Test

   Type the following command to start playwright test: npx playwright codegen localhost:3000



