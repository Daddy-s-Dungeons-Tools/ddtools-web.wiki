**NOTE:** This page is meant to provide environment setup instructions for developers that are totally new to React. Check out the [README](https://github.com/Daddy-s-Dungeons-Tools/ddtools-web#readme) for up-to-date build instructions.

In order to get started with the project, you will need to install several tools:

First, you will need a GitHub account.

### 1. Install Node.js
First, install the LTS version of [Node.js](https://nodejs.org/en/). This provides the foundation of our platform, which React JS then builds off of.
 - You can install the prebuilt binary for your platform [here](https://nodejs.org/en/download/), or follow the instructions for [installing with a package manager](https://nodejs.org/en/download/package-manager/)
 - If you need to use multiple versions of Node.JS, consider installing [Node Version Manager](https://github.com/nvm-sh/nvm) and installing Node through its command line tools.

**Note:** If you are on macOS, you should install Node or nvm through [Homebrew](https://brew.sh/) for better support and updates. 
 - You **must** use Homebrew if you are on an Apple Silicon (M1) processor, since Homebrew properly installs the ARM-supported version of Node.

### 2. Install Git
In order to properly push your changes and pull new versions to/from the repository, you will need to install [Git](https://git-scm.com/). There are several options for getting Git set up:
 - Download the [Git client binary](https://git-scm.com/downloads), which includes command-line tools and simple GUI tools.
 - Install [GitHub CLI](https://cli.github.com/)
   - If you installed the Git client binary, you will also need to install GitHub CLI to log in to GitHub
 - Install [GitHub Desktop](https://desktop.github.com/), a user-friendly GUI application for Git.
   - You can also use a third-party client such as [Tower](https://www.git-tower.com/mac) or [GitKraken](https://www.gitkraken.com/).

If you didn't install GitHub Desktop or another Git GUI, you will need to install and log in with the [GitHub CLI](https://cli.github.com/). Once the CLI tool has been installed, open a new terminal/bash/shell window and type `gh auth`, then follow the given steps to authenticate with GitHub.com.

To test out your Git installation, try cloning the repository. Open a new terminal/bash/shell window and use `cd <path to directory>` to move to your preferred install directory. Then run one of the following to download the repository to that directory:
 - With GitHub CLI: `gh repo clone Daddy-s-Dungeons-Tools/ddtools-web`
 - With Git: `git clone https://github.com/Daddy-s-Dungeons-Tools/ddtools-web.git`
A new directory called `ddtools-web` should be created, and you should see one of the following outputs:

<table align="center">
  <tr>
    <th>With Git</th>
    <th>With GitHub CLI</th>
   </tr> 
   <tr>
      <td>
        <img width="100%" alt="git" src="https://user-images.githubusercontent.com/12072877/168446945-66682297-ed95-4e5a-8b76-aaaafc881d80.png">
      </td>
      <td>
        <img width="100%" alt="gh" src="https://user-images.githubusercontent.com/12072877/168446961-37723967-84a2-49f9-99f6-e8025abfbc84.png">
      </td>
  </tr>
</table>

### 3. Install Firebase CLI
In order to work with components that use Firebase, you will need to install and set up [Firebase CLI](https://firebase.google.com/docs/cli), which provides tools for managing, viewing, and deploying Firebase projects.
 - Note that running Firebase functions requires Java to be installed and added to the system's PATH ([#25](https://github.com/Daddy-s-Dungeons-Tools/ddtools-web/issues/25))
 - The Firebase CLI can be installed as a standalone binary or through a package manager such as npm. For uniformity, I recommend using npm.
Test Firebase CLI by opening a new terminal/bash/shell window and run `firebase`. 
<table align="center">
  <tr>
    <th>Installing with npm</th>
    <th>Testing CLI</th>

   </tr> 
   <tr>
      <td>
        <img width="100%" alt="git" src="https://user-images.githubusercontent.com/12072877/168447520-3df6d1c5-f0d2-4596-955e-f44fd7d84257.png">
      </td>
      <td>
        <img width="100%" alt="gh" src="https://user-images.githubusercontent.com/12072877/168447514-2e342e9f-8f64-44e9-988f-0dab7de1acc9.png">
      </td>
  </tr>
</table>

### 4. Install Dependencies
All of the remaining dependencies for the platform are included in the `package.json` and `package-lock.json` files. These tell Node's package manager (npm) which packages to download and install automatically.

**Note:** `ddtools-web` contains _multiple_ projects- `frontend`, which contains the actual React app, and `functions`, which contains utilities involving Firebase. Be sure to `cd` into the correct folder before running anything!

Once you have cloned the repository to a folder on your computer, use `cd` to navigate to the cloned repository's location. Then, `cd` into either the `frontend` or `functions` folder, depending on which one you want to set up. Then, run `npm install` to download and install package dependencies.
 - `npm` is a part of Node. If you get an error involving the `npm` command not existing, verify that Node.js is properly installed and added to your path.
If all goes right, you should see something like this:
<div align="center"><img width="500" alt="npm-i" src="https://user-images.githubusercontent.com/12072877/168447309-2ab4d407-8c9a-4e38-bcf2-253973f2643f.png"><p><i>A local installation in Documents/D&D/ddtools</i></p></div>


### 5. Compile and Run
At this point, your installation is complete. You can compile and run a local version of the project with `npm run dev`. This compiles the project and starts the development webserver. Once the startup is complete, you can visit http://localhost:300 to view the local version of the project.
 - The development server support *hot-reloading*, meaning that any changes you make to the code will show up immediately in the browser.

![running](https://user-images.githubusercontent.com/12072877/168447932-3869f273-559a-413d-a8a1-5578e7d1a753.gif)

