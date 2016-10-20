1. Install dependencies: Git, Python3, Python3-PIP and Python3-Virtualenv.
  - `sudo apt-get install git python3 python3-pip python3-virtualenv`
2. Clone the repository.
  - `git clone https://github.com/luksireiku/polaris`
3. Go to the Polaris directory.
  - `cd polaris`
4. Copy the sample config file and add the bot token.
  - `mv bots/sample.json.example bots/mybot.json`
  - `nano bots/mybot.json`
5. Run it!
  - `./runme.sh`