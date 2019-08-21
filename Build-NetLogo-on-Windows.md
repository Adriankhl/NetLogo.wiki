Download Git Bash, sbt, zulu openjdk (https://www.azul.com/downloads/zulu-community/?&version=java-8-lts&os=windows&architecture=x86-64-bit&package=jdk-fx)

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
sbt -J-Xmx2048M all
sbt netlogo/run
```

Bundle NetLogo

```
sbt dist/buildNetLogo
```