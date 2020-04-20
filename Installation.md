
## Table of Contents

- [Linux](#linux)
  - [AUR](#aur-helper)
  - [Manual](#manual)
- [PyPi](#pypi)

---

Currently, Spotirec is only supported on Linux, however both Windows and
macOS are in the works.

### Linux

#### AUR Helper
Spotirec is packaged for [AUR](https://aur.archlinux.org/packages/spotirec-git/), and as such it can be installed using an AUR helper
```
yay -S spotirec-git
```

#### Manual
On any other distribution you need to install Spotirec manually. Spotirec has three dependencies
```
bottle>=0.12.17
requests>=2.22.0
Pillow>=6.2.1
```
If available, these **should** be installed as packages through your package manager. Alternatively, these can be installed through `pip` - this should only be done as a last resort.

Once these are installed, you can proceed to install Spotirec
```
git clone https://github.com/Badgie/spotirec.git
cd spotirec

mkdir -p /usr/bin
mkdir -p $HOME/.config/spotirec

install tuning-opts -t $HOME/.config/spotirec

python3 setup.py install --root="/" --prefix=/usr
```

---

Run the script in terminal for a first time setup
```
$ spotirec
```
The first time setup will cache access and refresh tokens used to perform various remote actions on your spotify account. The first time setup will host a localhost port and open this in your browser. On this page you simply log in to your spotify account to authorize access to Spotirec - once this is done, you can close the page and exit the script.

### PyPi
Spotirec is also packaged for [PyPi](https://pypi.org/project/spotirec/) and can be installed with `pip`

```
pip install spotirec
```

Note that this is primarily useful for using Spotirec as a dependency package for other packages. If you want to use Spotirec as a standalone after installing via `pip`, you need to create a runner script alike the one explained [here](https://github.com/Badgie/spotirec/wiki/Development#setup) - otherwise you should follow the [manual](#manual) install steps.