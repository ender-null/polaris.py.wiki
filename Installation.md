1. Install dependencies: Git, Python3, Python3-PIP and Python3-Virtualenv.
  - `sudo apt-get install git python3 python3-pip python3-virtualenv`
2. Clone the repository.
  - `git clone https://github.com/luksireiku/polaris`
3. Go to the Polaris directory.
  - `cd polaris`
4. Create a new Firebase project and import `extra/firebase.json` to the root node of the Firebase project database.
5. Download a Firebase service account for your project, rename it to `serviceAccountKey.json` and place it in the root of the Polaris folder.
6. Run it!
  - `./runme.sh`