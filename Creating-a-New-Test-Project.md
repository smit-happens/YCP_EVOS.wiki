1. Create new branch off of the "Develop" branch
2. Using Git, checkout that new branch you created
3. Create a new folder in the repository under "/YCP_EVOS/Test_Projects/{your project name}"
4. In VSCode, press Ctrl+N, navigate to your newly created folder and click "Select Folder" in the bottom right corner of the window
5. In VSCode, press Ctrl+Shift+P, type in "platformio: new terminal" (pressing Enter will auto-complete the command)
6. In the terminal tab that appears, if you have a Teensy 3.6 type in: "platformio init --board teensy36" or if you have a Teensy 3.5 type in: "platformio init --board teensy35"
7. After it initializes the directory, make a new file under the "src" folder and call it "main.cpp"
8. <TODO add more>