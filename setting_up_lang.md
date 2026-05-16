 > OK! Can you walk me through how you setup the environment to not use the "externally managed"? I would like to be able to do this
   more frequently.
▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀
✦ The "externally managed environment" error (introduced in PEP 668) is a safety feature in newer Python versions. It prevents you from
  accidentally breaking your system's Python installation (or Homebrew's) by installing conflicting packages globally.

  Here is the standard workflow I used to bypass that error safely:

  1. Create a Virtual Environment
  First, you create a isolated folder (usually named .venv) that contains its own copy of the Python interpreter and pip.

   1 python3 -m venv .venv

  2. Activate the Environment
  You must "enter" the environment so that your terminal knows to use the local Python/pip instead of the system ones.

   1 source .venv/bin/activate
  Note: Your terminal prompt will usually change to show (.venv) at the beginning.

  3. Install Packages
  Now that you are "inside," you can install whatever you want without affecting the rest of your computer.
   1 pip install langgraph langchain-google-genai geopy requests

  4. Run Your Script
  When you run your script while the environment is active, it will have access to all those packages.
   1 python agent_boi.py

  5. Deactivate (When finished)
  To go back to your normal system shell:
   1 deactivate

  ---

  Pro-Tip for your .zshrc
  Since you mentioned using a .zshrc file, many developers add this alias to make it faster:

   1 alias venv="python3 -m venv .venv && source .venv/bin/activate"
  Then, in any new project folder, you just type venv and you're ready to go!



 > `python3 -m venv .venv` created the "activate" file by default?  Is it a named environment?
▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀
✦ Yes, the activate file is created automatically by the venv module.

  To answer your specific questions:

   1. Is it created by default? Yes. When you run python3 -m venv .venv, Python creates a folder named .venv and populates it with a bin/
      directory (on macOS/Linux) containing those scripts, along with a copy (or symlink) of the Python interpreter.
   2. Is it a named environment? Not in the way systems like Conda work. In venv, the "name" of the environment is simply the name of the
      folder you created.
       * If you name the folder .venv, the prompt will show (.venv).
       * If you ran python3 -m venv my_project_env, the prompt would show (my_project_env).

  Because it is just a folder, you "delete" the environment simply by deleting that folder (rm -rf .venv). It isn't registered anywhere
  else on your system.
