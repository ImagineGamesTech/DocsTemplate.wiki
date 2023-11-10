# Installation
This guide will show you how to create your own simple docs.

> YOU NEED TO HAVE AN UNDERSTANDING OF GITHUB PAGES AND UPLOADING AND CREATING FILES IN GITHUB TO FOLLOW THIS TUTORIAL.
## Step 1 - Forking
1. Fork this repository.
2. Go into Settings > Pages > Branch [None ∨]
3. Select 'main'.
## Step 2 - Setting up the Docs
1. Download 'docs.sb3' from the root of the main branch.
2. Go to `https://turbowarp.org/editor?size=640x360`
3. Go to File > Load from your commputer
4. Select 'docs.sb3'.
5. Find this string in the 'Backdrops' and change it to your GitHub pages ID.

![Guide Image](https://imaginegamestech.github.io/DocsTemplate/wikisrc/IMG_4597.jpeg)

6. Click into 'text' and go into the 'Costumes' tab.

![Guide Image](https://imaginegamestech.github.io/DocsTemplate/wikisrc/IMG_4598.jpeg)

## Step 3 - Editing the Table of Contents
### Tips
* You can duplicate items by Right-Clicking one of the costumes and clicking 'Duplicate'.
* DO NOT DELETE THE BLANK COSTUME
* The name of a costume is the name of the Markdown file in the '/docs/' directory in the repository root. INCLUDE THE `.md`
* Click on the text and press the ![text button](https://imaginegamestech.github.io/DocsTemplate/wikisrc/textbutton.jpeg) button to edit it.

> WHEN YOU ARE FINISHED, GO TO File > Save to your computer OR YOU MAY LOSE ALL YOUR WORK!

## Step 4 - Compiling
1. Go to File > Package project.
2. Scroll down to the bottom and make sure your 'Enviroment' setting matches this.
![Enviroment Settings](https://imaginegamestech.github.io/DocsTemplate/wikisrc/packagersettings1.jpg)
3. Click the "Import Settings" button.
4. Download "/compiler-settings.json" from the root of this repository and select it to be imported.
5. Finally, press the red "Package" button!

## Step 5 - Getting the Docs Live
1. Unzip the file that was downloaded by the compiler.
2. Create a file at "/assets/README.md".
3. In this file, put this, or something similar: `This folder is used for storing the assets for the documentation.`
4. Go back to the root of the repository and upload the two files, `index.html` and `script.js` from the unzipped folder to GitHub.
5. Go into the "/assets/" folder you created.
6. Upload ALL of the files from "<unzipped-zip>/assets/" to the "/assets/" folder on the GitHub repository.
7. Wait for GitHub Pages to deploy your docs, then go to the Pages Site.

Finally, read the next guide for some important info.



