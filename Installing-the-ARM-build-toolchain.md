## On Ubuntu 16.04 LTS

* First, to get the in-systems programmer for the LPC, `git clone https://github.com/MITEVT/lpc21isp` into any folder (e.g. ~/scripts/). Then `cd` into the directory, e.g., `cd ~/scripts/lpc21isp`. Then build the programmer: `make`. Add the binaries and folder to your `$PATH` by adding the following to your `~/.bashrc`: `export PATH="$PATH:$~/scripts/lpc21isp"`. Update your installed `.bashrc` with `source ~/.bashrc`.

* Next, download the ARM toolchain from apt package repositories: `gcc-arm-embedded` (https://launchpad.net/~team-gcc-arm-embedded/+archive/ubuntu/ppa) and follow the three instructions on there!

 - `sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`
 - `sudo apt-get update`
 - `sudo apt-get install gcc-arm-embedded`

###For getting and building EVT modules' firmware

* `git clone --recursive https://github.com/MITEVT/opelEE` in any directory. This will download all of the various submodules in the repository containing all OpelEE projects and the shared FSAE/EVT BMS. Run `make` in the appropriate firmware folder (that has a Makefile) to compile any project.