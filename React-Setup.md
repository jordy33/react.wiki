### Setup


1. Go to the Node.js Downloads page [[here]](https://nodejs.org/en/download/)
2. Download Node.js for macOS by clicking the "Macintosh Installer" option
3. Run the downloaded Node.js .pkg Installer

Run the installer, including accepting the license, selecting the destination, and authenticating for the install
.
You're finished!
To ensure Node.js has been installed, run in your terminal:
```
node -v
```
You should get something like
```
v10.15.3
```

4. Update Your npm Version
As one last step for good measure, we'll update your version of npm.

Node.js always ships with a specific version of npm - Node.js doesn't (and shouldn't!) automatically update npm. The npm releases aren't synced with Node.js releases. Because of this, there's almost always a newer version of npm than the one that is installed by default with a given version of Node.

To easily update your version of npm, you can run the following command:
```
sudo npm install npm --global 
```
