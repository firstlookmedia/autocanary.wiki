AutoCanary isn't in the repositories of any Linux distributions yet, so you'll have to build it from source. Luckily this isn't all that hard. These instructions are for Debian-based distributions, such as Debian, Ubuntu, and Linux Mint. Start by opening a terminal.

Install the dependencies:

```sh
sudo apt-get install -y build-essential fakeroot python-all python-stdeb python-qt4 gnupg2
```

Get the AutoCanary source code:

```ssh
git clone https://github.com/firstlook/autocanary.git
cd autocanary
```

Build and install the .deb:

```sh
install/build_deb.sh
sudo dpkg -i deb_dist/autocanary_*.deb
```