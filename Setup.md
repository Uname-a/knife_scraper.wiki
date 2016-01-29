#Setting up the the environment

The easiest way to set up Sopel and these SharpExtensions is by first setting up a virtual env:

`cd ~`
`pip install virtualenv`
`virtualenv sharpextensions`

To use this virtualenv use the activate script

`source ~/sharpextensions/bin/activate`
# Cloning the Repositories
Now to run sopel we're going to first use git to clone sopel and then clone the SharpExtensions modules.

`mkdir ~/development_bot`
`cd ~/development_bot`
`git clone https://github.com/sopel-irc/sopel.git`
`git clone https://github.com/Uname-a/knife_scraper.git`

Now each of these libraries repositories resides in ~/development_bot

For this example we are using python 2.7 and need to also install backports.ssl_match_hostname with

`pip install backports.ssl_match_hostname`

# Running the script
Using the setup.py utility will install the current version of sopel into ~/sharpextensions/lib/python2.7/site-packages/sopel - but we don't want to do this. Instead we we run sopel.py which uses the files directly from the repository.

## Configuration
This assumes that a .sopel directory already exists. If it does not exist it can be created. We will assume that the file default.cfg exists and is properly set up.

To add the SharpExtensions modules set 

`extra=~/current_bot/knife_scraper

## Updating both sopel and SharpExtensions

As long the sopel.py process is started in the ~/current_bot/sopel, sending a [botname]: update command will execute a git pull and properly updated the bot. However, no feedback regarding success or failure is displayed.

To additionally update the modules in the SharpExtensions repository, a second update utility is provided that can be called with the command 'seup'. This will git pull SharpExtensions and run a reload on sopel.