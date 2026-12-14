<h1 align="center">
 FractGen<br />
 <span style="font-size: 75%;">An Extensible Fractal Generator</span><br />
 <a href="https://www.nntb.no/~dreibh/fractalgenerator/">
  <span style="font-size: 75%;">https://www.nntb.no/~dreibh/fractalgenerator</span>
 </a>
</h1>


# 💡 What is FractGen?

The FractGen (Fractal Generator) software suite is a collection of Qt/KDE-based programs to generate fractal images (e.g., the Mandelbrot set). The size of the calculated images is only limited by the computer's virtual memory. That is, images may use the full printer resolution! I created this program as an example of object-oriented programming and writing Qt/KDE applications for our Linux Workshop&nbsp;2003. The goal of this workshop was to continue this basic application as an Open Source project.

The package consists of 3&nbsp;programs:

- [FractGen](#-fractgen) (Qt version of FractGen)
- [KFractGen](#-kfractgen) (KDE version of FractGen)
- [CLIFractGen](#-clifractgen) (command-line version of FractGen)

FractGen provides internationalisation&nbsp;(i18n) support. That is, translation files for the output of the programs are supported. You can support the project by contributing translations for your language.


# 📚 FractGen

FractGen is the [Qt](https://doc.qt.io/) version of the fractal generator program. That is, it provides a Qt-based GUI.
It can simply be started via the GUI menu (depending on the desktop environment), or from the command-line:

```bash
fractgen
```

Alternatively, it is also possible to specify one or more input files (e.g., <a type="application/x-fractgen" href="src/examples/alpha01.fsf">`alpha01.fsf`</a>, <a type="application/x-fractgen" href="src/examples/beta04.fsf">`beta04.fsf`</a>, <a type="application/x-fractgen" href="src/examples/delta07.fsf">`delta07.fsf`</a>). These input files will then be loaded:

```bash
fractgen alpha01.fsf beta04.fsf delta07.fsf
```


# 📚 KFractGen

KFractGen is the [KDE](https://develop.kde.org/) version of the fractal generator program. That is, it provides a KDE-based GUI (which itself is based on Qt).
It can simply be started via the GUI menu (depending on the desktop environment), or from the command-line:

```bash
kfractgen
```

Alternatively, it is also possible to specify one or more input files (e.g., <a type="application/x-fractgen" href="src/examples/gamma01.fsf">`gamma01.fsf`</a>, <a type="application/x-fractgen" href="src/examples/delta03.fsf">`delta03.fsf`</a>, <a type="application/x-fractgen" href="src/examples/kappa02.fsf">`kappa02.fsf`</a>). These input files will then be loaded:

```bash
kfractgen gamma01.fsf delta03.fsf kappa02.fsf
```


# 📚 CLIFractGen

CLIFractGen is the command-line version of the fractal generator program. That is, it does not provide a GUI and can be used to process FractGen input files via scripts.

* Process <a type="application/x-fractgen" href="src/examples/epsilon10.fsf">`epsilon10.fsf`</a> and generate 1920x1080 (Full HD resolution) in PNG output format with a maximum of 2500&nbsp;iterations:
  ```bash
  clifractgen -W 1920 -H 1080 -M 2500 epsilon10.fsf epsilon10.png
  ```

* Process <a type="application/x-fractgen" href="src/examples/gamma05.fsf">`gamma05.fsf`</a> and generate 3840x2160 (Ultra-HD 4K resolution) in WebP output format with a maximum of 5000&nbsp;iterations:

  ```bash
  clifractgen -W 3840 -H 2160 -M 5000 gamma05.fsf gamma05.webp
  ```

* Find all files matching pattern `*.fsf` in the local directory (e.g., using the examples from [`src/examples`](src/examples), and generate 3840x2160 WebP images:

  ```bash
  find . -name "*.fsf" | xargs -I§ clifractgen -W 3840 -H 2160 -M 5000 § §.webp
  ```

* The manpage of CLIFractGen contains details and further examples:

  ```bash
  man clifractgen
  ```


# 😀 Examples

These and further example input files can be found in [`src/examples`](src/examples).

<table summary="Fractal Generation Examples" style="table-layout: fixed; width: 100%;">
 <tr>
  <td style="vertical-align: middle; width: 33.33%;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/delta11.webp">
      <img alt="Example delta11.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/delta11.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/delta11.fsf">delta11.fsf</a></tt><br />
   </p>
  </td>
  <td style="vertical-align: middle; width: 33.33%;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/epsilon06.webp">
      <img alt="Example epsilon06.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/epsilon06.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/epsilon06.fsf">epsilon06.fsf</a></tt><br />
   </p>
  </td>
  <td style="vertical-align: middle; width: 33.33%;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/gamma08.webp">
      <img alt="Example gamma08.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/gamma08.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/gamma08.fsf">gamma08.fsf</a></tt><br />
   </p>
  </td>
 </tr>

 <tr>
  <td style="vertical-align: middle;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/gamma10.webp">
      <img alt="Example gamma10.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/gamma10.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/gamma10.fsf">gamma10.fsf</a></tt><br />
   </p>
  </td>
  <td style="vertical-align: middle;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/kappa11.webp">
      <img alt="Example kappa11.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/kappa11.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/kappa11.fsf">kappa11.fsf</a></tt><br />
   </p>
  </td>
  <td style="vertical-align: middle;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/lambda01.webp">
      <img alt="Example lambda01.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/lambda01.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/lambda01.fsf">lambda01.fsf</a></tt><br />
   </p>
  </td>
 </tr>

 <tr>
  <td style="vertical-align: middle;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/nu08.webp">
      <img alt="Example nu08.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/nu08.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/nu08.fsf">nu08.fsf</a></tt><br />
   </p>
  </td>
  <td style="vertical-align: middle;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/phi04.webp">
      <img alt="Example phi04.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/phi04.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/phi04.fsf">phi04.fsf</a></tt><br />
   </p>
  </td>
  <td style="vertical-align: middle;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/psi09.webp">
      <img alt="Example psi09.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/psi09.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/psi09.fsf">psi09.fsf</a></tt><br />
   </p>
  </td>
 </tr>

 <tr>
  <td style="vertical-align: middle;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/sigma06.webp">
      <img alt="Example sigma06.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/sigma06.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/sigma06.fsf">sigma06.fsf</a></tt><br />
   </p>
  </td>
  <td style="vertical-align: middle;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/theta04.webp">
      <img alt="Example theta04.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/theta04.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/theta04.fsf">theta04.fsf</a></tt><br />
   </p>
  </td>
  <td style="vertical-align: middle;">
   <p style="text-align: center;">
    <a href="https://www.nntb.no/~dreibh/fractalgenerator/examples/7680x4320/tau06.webp">
      <img alt="Example tau06.fsf" src="https://www.nntb.no/~dreibh/fractalgenerator/examples/1280x720/tau06.webp" width="100%" />
    </a><br />
    <tt><a type="application/x-fractgen" href="src/examples/tau06.fsf">tau06.fsf</a></tt><br />
   </p>
  </td>
 </tr>

</table>


# 📦 Binary Package Installation

Please use the issue tracker at [https://github.com/dreibh/fractgen/issues](https://github.com/dreibh/fractgen/issues) to report bugs and issues!

## Ubuntu Linux

For ready-to-install [Ubuntu Linux](https://ubuntu.com/) packages of FractGen, see the [Launchpad PPA for Thomas Dreibholz](https://launchpad.net/~dreibh/+archive/ubuntu/ppa/+packages?field.name_filter=fractgen&field.status_filter=published&field.series_filter=)!

```bash
sudo apt-add-repository -sy ppa:dreibh/ppa
sudo apt-get update
sudo apt-get install fractgen
```

## Debian Linux

For ready-to-install [Debian Linux](https://www.debian.org/) packages of FractGen, see the [Open Build Service PPA for Thomas Dreibholz](https://build.opensuse.org/project/show/home:dreibh)!

Add the PPA repository:

```bash
. /etc/os-release
DISTRIBUTION="Debian_${VERSION_ID:-$([ "${VERSION_CODENAME:-}" = sid ] && echo Unstable || echo Testing)}"
URL="https://download.opensuse.org/repositories/home:/dreibh/${DISTRIBUTION}"
KEY="/etc/apt/keyrings/dreibh-obs.gpg"

curl -fsSL "${URL}/Release.key" | sudo gpg --batch --yes --dearmor -o "${KEY}"
printf "deb [signed-by=%s] %s/ /\ndeb-src [signed-by=%s] %s/ /\n" "${KEY}" "${URL}" "${KEY}" "${URL}" | \
   sudo tee /etc/apt/sources.list.d/obs-dreibh.list
sudo apt update
```

Then, install FractGen:

```bash
sudo apt-get install fractgen
```

## Fedora Linux

For ready-to-install [Fedora Linux](https://fedoraproject.org/) packages of FractGen, see the [COPR PPA for Thomas Dreibholz](https://copr.fedorainfracloud.org/coprs/dreibh/ppa/package/fractgen/)!

```bash
sudo dnf copr enable -y dreibh/ppa
sudo dnf install fractgen
```

## OpenSUSE Linux

For ready-to-install [OpenSUSE Linux](https://www.opensuse.org/) packages of FractGen, see the [Open Build Service PPA for Thomas Dreibholz](https://build.opensuse.org/project/show/home:dreibh)!

Add the PPA repository:

```bash
. /etc/os-release
[[ $VERSION_ID =~ ^[0-9]+\.[0-9]+$ ]] && DISTRIBUTION="${VERSION_ID}" || DISTRIBUTION="${NAME// /_}"
URL="https://download.opensuse.org/repositories/home:/dreibh/${DISTRIBUTION}"
rpm --import "${URL}/repodata/repomd.xml.key"
zypper addrepo -f "${URL}/" dreibh-obs
```

Then, install FractGen:

```bash
sudo zypper install fractgen
```

## Alpine Linux

For ready-to-install [Alpine Linux](https://alpinelinux.org/) packages of FractGen, see the [Open Build Service PPA for Thomas Dreibholz](https://build.opensuse.org/project/show/home:dreibh)!

Add the PPA repository:

```bash
DISTRIBUTION="Alpine_Latest_community"
URL="https://download.opensuse.org/repositories/home:/dreibh"
wget -O \
   /etc/apk/keys/home:dreibh@build.opensuse.org-527a4e72.rsa.pub \
   "${URL}/${DISTRIBUTION}/x86_64/home:dreibh%40build.opensuse.org-527a4e72.rsa.pub"
if ! grep -q "^${URL}/${DISTRIBUTION}" /etc/apk/repositories ; then
   echo "${URL}/${DISTRIBUTION}" | sudo tee -a /etc/apk/repositories
fi
```

Then, install FractGen:

```bash
sudo apk add fractgen
```

## FreeBSD

For ready-to-install [FreeBSD](https://www.freebsd.org/) packages of FractGen, it is included in the ports collection; see [FreeBSD ports tree index of graphics/fractgen/](https://cgit.freebsd.org/ports/tree/graphics/fractgen/)!

```bash
sudo pkg install fractgen
```

Alternatively, to compile it from the ports sources:

```bash
cd /usr/ports/graphics/fractgen
make
sudo make install
```

## NetBSD

FractGen supports [NetBSD](https://netbsd.org/). However, there is no NetBSD packaging yet. Just build from sources!

## OpenBSD

FractGen supports [OpenBSD](https://www.openbsd.org/). However, there is no OpenBSD packaging yet. Just build from sources!

## Solaris (OpenIndiana)

FractGen supports [Solaris (OpenIndiana)](https://www.openindiana.org/). However, there is no Solaris packaging yet. Just build from sources!

## GNU Hurd

FractGen supports [GNU Hurd](https://www.gnu.org/software/hurd/) ([Debian GNU/Hurd](https://www.debian.org/ports/hurd/)). However, there is no Debian GNU/Hurd PPA on Open Build Service available yet. Just build from sources!

## Homebrew (Apple, Linux)

For the [Homebrew](https://brew.sh/) formula of FractGen, see [Thomas Dreibholz's Homebrew Tap](https://github.com/dreibh/homebrew-tap)!

Add tap:

```bash
brew tap dreibh/tap
brew trust dreibh/tap
```

Then, install FractGen:

```bash
brew install dreibh/tap/fractgen
```


# 💾 Build from Sources

FractGen is released under the [GNU General Public License&nbsp;(GPL)](https://www.gnu.org/licenses/gpl-3.0.en.html#license-text).

Please use the issue tracker at [https://github.com/dreibh/fractgen/issues](https://github.com/dreibh/fractgen/issues) to report bugs and issues!

## Development Version

The Git repository of the FractGen sources can be found at [https://github.com/dreibh/fractgen](https://github.com/dreibh/fractgen):

```bash
git clone https://github.com/dreibh/fractgen
cd fractgen
sudo ci/get-dependencies --install
cmake .
make
```

Optionally, for installation to the standard paths (usually under `/usr/local`):

```bash
sudo make install
```

Note: The script [`ci/get-dependencies`](https://github.com/dreibh/fractgen/blob/master/ci/get-dependencies) automatically installs the build dependencies under Debian/Ubuntu Linux, Fedora Linux, OpenSUSE Linux, Alpine Linux, FreeBSD, and Debian GNU/Hurd. For manual handling of the build dependencies, take a look at the packaging configuration files:

* [`debian/control`](https://github.com/dreibh/fractgen/blob/master/debian/control) (Debian/Ubuntu Linux, Debian GNU/Hurd),
* [`fractgen.spec`](https://github.com/dreibh/fractgen/blob/master/rpm/fractgen.spec) (Fedora Linux, OpenSUSE Linux),
* [`APKBUILD`](https://github.com/dreibh/fractgen/blob/master/packaging/APKBUILD) (Alpine Linux),
* [`Makefile`](https://github.com/dreibh/fractgen/blob/master/freebsd/fractgen/Makefile) (FreeBSD), and
* [`fractgen.rb`](https://github.com/dreibh/fractgen/blob/master/packaging/fractgen.rb) (Homebrew).

Contributions:

* Issue tracker: [https://github.com/dreibh/fractgen/issues](https://github.com/dreibh/fractgen/issues).
  Please submit bug reports, issues, questions, etc. in the issue tracker!

* Pull Requests for FractGen: [https://github.com/dreibh/fractgen/pulls](https://github.com/dreibh/fractgen/pulls).
  Your contributions to FractGen are always welcome!

* CI build tests of FractGen: [https://github.com/dreibh/fractgen/actions](https://github.com/dreibh/fractgen/actions).

* Coverity Scan analysis of FractGen: [https://scan.coverity.com/projects/dreibh-fractgen](https://scan.coverity.com/projects/dreibh-fractgen).

## Release Versions

See [https://www.nntb.no/~dreibh/fractalgenerator/#current-stable-release](https://www.nntb.no/~dreibh/fractalgenerator/#current-stable-release) for release packages!


# 🔗 Useful Links

* [Qt](https://doc.qt.io/)
* [KDE](https://develop.kde.org/)
* [Linux Weekly News](https://lwn.net)
* [Linux.org](https://www.linux.org)
