Welcome to the Teslaterm wiki!

Teslaterm is a front end for Tesla coils running UD3/UD3+ boards and firmware.  It provides live telemetry and blackbox like recording for running tesla coils

See [UD3 Wiki](https://github.com/Netzpfuscher/UD3/wiki) for more details on the hardware and firmware side.

<img width="972" height="716" alt="teslaterm" src="https://github.com/user-attachments/assets/209c1aec-c838-418a-a703-b3d85af64292" />


## Get Teslaterm

Prebuilt binaries for windows and linux are available on the [Releases](https://github.com/malte0811/Teslaterm/releases) page

## Support
Join the UD3 community Discord server for support and collaboration.
[Discord](https://discord.gg/ZKQQA6aHqx)

## Connect to a UD3 board

You can either connect over the serial port, which provides limited functionality

The recommended method is using a Fibernet link.  

### Build from Source

The project is a Node.js-based application (written in TypeScript/JavaScript) that uses Electron for a desktop GUI interface, along with dependencies like serialport for hardware communication 

If you want to build, here are the instructions for windows

-A clone of this repo  
-Node.js: Download and install the LTS version from the official site (nodejs.org). This includes npm (Node Package Manager). Restart your command prompt or terminal after installation.  
-Optional but recommended: A code editor like Visual Studio Code for making changes.

Open a command windows or powershell

Run this to download all required packages listed in package.json:  
`npm install`  
This will take a few minutes...  It may suggest you run `npm audit fix`.  Do that.

Check available build scripts:  
The project should have predefined scripts in package.json for building/running. List them with:  
`npm run`

Run the build script (this compiles TypeScript to JavaScript if applicable, using webpack or similar):  
`npm run build`

You might see errors that common in Electron projects using Webpack 5+, where Node.js core modules like fs and path (pulled in indirectly via the electron module) aren't automatically polyfilled or resolved in the renderer process bundle. This happens because the renderer code is treated like browser code by default, but Electron's renderer has partial Node.js access (depending on configuration like nodeIntegration).

Since the project runs Webpack without a custom config file (confirmed by the lack of --config in the build command and typical setups for similar repos), the simplest fix is to instruct Webpack to ignore these modules (as they're not actually needed at runtime in the renderer—Electron provides the necessary APIs via imports like ipcRenderer).

To fix this, open `webpack.config.js` and add the fallback section

	resolve: {
		extensions: ['.tsx', '.ts', '.js'],
		fallback: {
      		"fs": false,  // Ignore fs
      		"path": false  // Ignore path; if actually needed, install 'path-browserify' and set to require.resolve('path-browserify')
    	     }
	},

Launch the app  
`npm start`

