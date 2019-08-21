Download Git Bash
```text
cd  ~/git
git clone https://github.com/NetLogo/NetLogo.git
cd NetLogo
git checkout 6.1.0
git checkout -b working-6.1.0
git submodule update --init
```

Since I don't have mathematica on Windows do `rm -rf Mathematica-Link`