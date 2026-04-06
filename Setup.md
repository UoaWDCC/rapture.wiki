# Installs
If at any point of the installation you dont know what to do, ran into an error or are just uncomfortable with some of the installations contact Shazeel on Discord (touchpadgamer)
## Docker (START THIS FIRST, TAKES LONGEST)
https://docs.docker.com/desktop/setup/install/windows-install/
<img width="1198" height="484" alt="image" src="https://github.com/user-attachments/assets/ed1db54c-e65c-4bf1-bdcf-72022d464230" />
Install relevant Docker, for windows its usually Windows - x86_64

open and let docker install run can take a little while (5 minutes ish).
<img width="526" height="365.5" alt="image" src="https://github.com/user-attachments/assets/d7fabcae-3136-4174-b212-b54a6ba6ef1e" />
Close, restart windows and then open docker.

Docker will have a button in the middle of the screen asking to install Windows Linux Subsytem, Click that button and follow the instructions.

## Node.JS
https://nodejs.org/en/download

Install Relevant Node.JS install, for windows do the Windows Installer MSI
<img width="891" height="480.5" alt="image" src="https://github.com/user-attachments/assets/1e4329cc-0617-4419-9161-5589ce2d64bb" />

Run Installer, accept terms and conditions then hit next till you hit this page. Then click the box and continue.
<img width="384" height="302.5" alt="image" src="https://github.com/user-attachments/assets/32dc6695-c5d1-48aa-9f81-b9efa72958a4" />

After finishing installer another window will open hit any key twice to continue. 
<img width="872.5" height="473.5" alt="image" src="https://github.com/user-attachments/assets/eb1fd049-7489-4a8b-8d56-5f71fe145a54" />

Then another blue window will open let it run to completion
<img width="848" height="620" alt="image" src="https://github.com/user-attachments/assets/07f5281e-3bc7-44cf-a9c7-a7fee5ad58e7" />

Once that closes Node.js is installed.

## Visual Studio Code
https://code.visualstudio.com/
Install  Visual Studio Code.
<img width="1127.5" height="385" alt="image" src="https://github.com/user-attachments/assets/5a7d9b9a-3420-4815-9dda-eb50355e1294" />

Then Install Prettier and Tailwind CSS extensions. To do this click extensions on the left side bar, type Prettier,TailwindCSS or ESLint into the search bar select it, then click install.
<img width="606.5" height="381.5" alt="image" src="https://github.com/user-attachments/assets/25baf289-78b8-4c29-b02d-3abba3b06457" />


## Github Desktop
If you are new to git i recommend downloading and installing github desktop. If you are confident with git already and have your own methods skip this install.

https://desktop.github.com/download/
Install github desktop. Then login using the github account you provided us with your applications
<img width="1185" height="623.5" alt="image" src="https://github.com/user-attachments/assets/eb734e57-6eac-4ad8-a3b9-75ab48996854" />




# Repository
Accept Repository invite in your email if you have not already. If you have not received access let Shazeel know.

If using github desktop, select File -> Clone Repository and select studio Rapture . **If you have one drive than do not put it on a folder attached to one drive - contact Shazeel for help if needed**
<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/597ae420-5b7a-4ae1-b1e3-a2bf899a1ab0" />

if using command line do `git clone https://github.com/UoaWDCC/rapture.git`.

Then you can open this folder in visual studio code.

Once open in vscode, open the terminal to do this select Terminal -> New Terminal in the top left, a new terminal should open up on the bottom of the window.
<img width="1188" height="774" alt="image" src="https://github.com/user-attachments/assets/d7ae8341-e584-4866-b5d2-3b1701def013" />

Then type in `npm install pnpm` let that run and then type in `npm install`.

Now the repository is setup

# Run the Repo
Make sure Docker is running before continuing.

In the terminal type in `pnpm run dev`. For those who now what they are doing this runs the NextJs server and the docker compose file for local stripe and and database launching.

After this command happens ctrl+click or copy and paste the local host url into your browser. http://localhost:3000

To access the admin panel put /admin at the end of the url : http://localhost:3000
<img width="666" height="414" alt="image" src="https://github.com/user-attachments/assets/f4c4f9b5-5ba7-4fd6-85a0-957e5304d052" />






