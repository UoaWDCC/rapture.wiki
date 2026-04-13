
Accept Repository invite in your email if you have not already. If you have not received access let Shazeel know.

If using github desktop, select File -> Clone Repository and select studio Rapture . **If you have one drive then do not put it on a folder attached to one drive - contact Shazeel for help if needed**
<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/eac8469d-3c52-4506-829a-00a854f71036" />

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/597ae420-5b7a-4ae1-b1e3-a2bf899a1ab0" />

if using command line do `git clone https://github.com/UoaWDCC/rapture.git`.

Then you can open this folder in visual studio code.

Once open in vscode, open the terminal to do this select Terminal -> New Terminal in the top left, a new terminal should open up on the bottom of the window.
<img width="1188" height="774" alt="image" src="https://github.com/user-attachments/assets/d7ae8341-e584-4866-b5d2-3b1701def013" />

Then type in `npm install pnpm --legacy-peer-deps` let that run and then type in `pnpm install`.

if you get an error like this : 
<img width="1209" height="147" alt="image" src="https://github.com/user-attachments/assets/55c4a8e6-fa42-4c1b-9460-a54be9823fd2" />

then in the terminal run the command `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`. after that redo the earlier commands.

Now the repository is setup

# Run the Repo
Make sure Docker is running before continuing.

In the terminal type in `pnpm run dev`. For those who now what they are doing this runs the NextJs server and the docker compose file for local stripe and and database launching.

After this command happens ctrl+click or copy and paste the local host url into your browser. http://localhost:3000

To access the admin panel put /admin at the end of the url : http://localhost:3000
<img width="666" height="414" alt="image" src="https://github.com/user-attachments/assets/f4c4f9b5-5ba7-4fd6-85a0-957e5304d052" />






