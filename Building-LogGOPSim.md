Build instructions are included in LogGOPSim's `README` file.  These instructions provide additional details to help expedite the build process for new users.

Prerequisites:

* GRAPHVIZ
    * `git clone https://gitlab.com/graphviz/graphviz.git/`
    * `git checkout stable_release_2.42.2`
    * Fairly standard autotools build; instructions are available in `doc/build.html`
    * Replace `-I/usr/include/graphviz` in the LogGOPSim `Makefile` with the path of the installed headers (if necessary).
    * Add a `-L` option to `LDFLAGS` in the LogGOPSim `Makefile` with the path of the installed libraries (if necessary).

* RE2C
    * `git clone https://github.com/skvadrik/re2c.git`
    * Fairly standard autotools build; instructions are available in `README.md`

* GENGETOPT
    * `git://git.savannah.gnu.org/gengetopt.git` (`git checkout tags/<release number>`)
    * Build instructions are available in `INSTALL` and `NOTES` 

* SCHEDGEN
    * tarball at: `https://htor.inf.ethz.ch/research/LogGOPSim/Schedgen-1.1.tgz`
    * Untar and `make`