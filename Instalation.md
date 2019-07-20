It is highly recommended to use pipenv to install CME fork so it's dependencies don't create conflicts with your system packages.

## Kali/Debian

If not already have these libraries and pipenv installed:

`#~ apt-get install -y libssl-dev libffi-dev python-dev build-essential`
`#~ pip install --user pipenv`

`#~ git clone --recursive https://github.com/rammolina/CrackMapExec/`
`#~ cd CrackMapExec && pipenv install`
`#~ pipenv shell`
`#~ python setup.py install`
