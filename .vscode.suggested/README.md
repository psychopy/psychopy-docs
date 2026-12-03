# Editing PsychoPy docs using VS Code 

## Getting set up
- Create a local clone of this repository (same process as [forking the PsychoPy repo](https://psychopy.org/developers/setupfork), only with psychopy-docs instead)
- Open the folder in VS Code
- Doing so should create a `.vscode` folder - this won't be synced with GitHub, so you can put whatever you like in there without it affecting the repo
- From this folder (`.vscode.suggested`), click and drag the file PsychoPy Documentation.code-profile onto the main code area
- In the resulting dialog, click "Create", it'll be busy for a bit while it installs extensions
- Click the "Add folder" button in the "Folders & Workspaces" section and choose the `psychopy-docs` folder (this means it'll use this workspace whenever you open that folder)
- Click the dropdown arrow on the "New Profile" button and choose "Import profile"
- Choose the file 
- Copy `launch.json` to this folder, this will add an option to your "Run & Debug" panel on the left which builds the documentation

## Building the documentation
- First you'll need to setup a Python environment, you can use your preferred method (e.g. `uv`) or use the Environment Managers panel from the VS Code Python extension (which will be installed after you'd completed the steps above)
- Make sure that environment is the active one for this project (click the tick next to it in Environment Managers)
- Select "Build docs" and press the run button in the Run And Debug panel

## Previewing the documentaiton
- Once built, the documentation should be in the `build/html` folder
- You can preview any page (`.html` file) in that folder by right clicking it and choosing "Show preview"
- This view will update whenever the files in `build/html` change, so when you make a change you just need to run the build again and the tab should update