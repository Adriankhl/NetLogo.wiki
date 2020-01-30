Download Git Bash, sbt, corretto openjdk 8 (https://github.com/corretto/corretto-8/releases)

```text
cd  ~/git
git clone https://github.com/NetLogo/NetLogo.git
cd NetLogo
git checkout 6.1.0
git checkout -b working-6.1.0
git submodule update --init
```

Since I don't have mathematica on Windows do `rm -rf Mathematica-Link`

For sbt 1.2.8

```
sbt -mem 2048 all
sbt netlogo/run
```