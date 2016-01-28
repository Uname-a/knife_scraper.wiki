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
Using the setup.py utilty with install the current version of sopen into ~/sharpextensions/lib/python2.7/site-packages/sopel - but we don't want to do this. Insatea