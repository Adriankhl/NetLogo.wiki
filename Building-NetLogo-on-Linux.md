Since there are too much information in the main wiki page. I would like to document here my personal experience on building, using, and developing NetLogo based on a stable version.

## Some background
OS: Linux Mint 19.1 64bit, (basically same as Ubuntu)

Mathematica: 11.0.1

Target: Build NetLogo 6.1.0

## Start preparing the environment

Install the dependencies:

```text
sudo apt install git curl pandoc nodejs openjdk-8* openjfx wget
```

Run `sudo update-alternatives --config java` and choose the appropiate openjdk-8.


Javapackager is provided in the openjfx package, but you need to tell `update-alternatives` where is the binary.



```text
sudo update-alternatives --install /usr/bin/javapackager javapackager /usr/lib/jvm/java-8-openjdk-amd64/bin/javapackager 1
```

Currently (2019-6-4), there is a bug in the openjfx of Ubuntu (https://bugs.launchpad.net/ubuntu/+source/openjfx/+bug/1799946), so you have to downgrade the package by `sudo apt install openjfx=8u161-b12-1ubuntu2 libopenjfx-java=8u161-b12-1ubuntu2 libopenjfx-jni=8u161-b12-1ubuntu2`.

Wkhtmltopdf is needed to create pdf documentations of NetLogo. Default Ubuntu repository contains a wkhtmltopdf package, but it is not the required QT patched version.  You need to do the following to install the wkhtmltopdf patched QT:

```text
cd ~/Downloads
sudo apt install libfontenc1 xfonts-75dpi xfonts-base xfonts-encodings xfonts-utils openssl build-essential libssl-dev libxrender-dev git-core libx11-dev libxext-dev libfontconfig1-dev libfreetype6-dev fontconfig
wget https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox_0.12.5-1.bionic_amd64.deb
sudo dpkg -i wkhtmltox_0.12.5-1.bionic_amd64.deb
sudo apt --fix-broken install
```

Besides, you need to install Mathematica in order to build the NetLogo-Mathematica plugin.

## Cloning the repository

Do the following to download all the files:

```text
cd  ~/git
git clone https://github.com/NetLogo/NetLogo.git
cd NetLogo
git checkout 6.1.0
git checkout -b working-6.1.0
git submodule update --init
```

## Building NetLogo

Now you can use `sbt` to build NetLogo.

```text
./sbt all
```

To test the build, you can run `./sbt netlogo/run` to start the GUI. 

Open `NetLogo/Mathematica-Link/build.sbt`, you will see:

```text
libraryDependencies +=
  "com.wolfram.jlink" % "JLink" % "10.3.0" from
"file:///Applications/Mathematica.app/Contents/SystemFiles/Links/JLink/JLink.jar"
```

You need to modify `/Applications/Mathematica.app/Contents/SystemFiles/Links/JLink/JLink.jar` to the path of `JLink.jar` of your Mathematica. Also modify "10.3.0" to your Mathematica version.

Finally, build the NetLogo release:

```text
./sbt dist/buildNetLogo
./sbt "dist/packageLinuxAggregate 1.8-universal"
```

## Run NetLogo

The build can be found in `NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4`. However, for some reasons, native binaries in my build including `NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4/NetLogo` doesn't work. To use NetLogo, I have to do use the jar file.


Run NetLogo GUI:

```text
cd "NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4/app"
java -jar netlogo-6.0.4.jar
```

Or you can follow the suggestion in `NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4/app/NetLogo.cfg`. Suppose you NetLogo root directory is located at `your-path-to-NetLogo`, you can create a bash file `NetLogo.sh` to run NetLogo GUI:

```text
#!/bin/bash

CLASSPATH="args4j-2.0.12.jar:asm-all-5.0.4.jar:asm-all-5.0.4.jar:autolink-0.6.0.jar:behaviorsearch.jar:commons-codec-1.10.jar:commons-logging-1.1.1.jar:config-1.3.1.jar:flexmark-0.20.0.jar:flexmark-ext-autolink-0.20.0.jar:flexmark-ext-escaped-character-0.20.0.jar:flexmark-ext-typographic-0.20.0.jar:flexmark-formatter-0.20.0.jar:flexmark-util-0.20.0.jar:gluegen-rt-2.3.2.jar:httpclient-4.2.jar:httpcore-4.2.jar:httpmime-4.2.jar:jcommon-1.0.16.jar:jfreechart-1.0.13.jar:jhotdraw-6.0b1.jar:jmf-2.1.1e.jar:jogl-all-2.3.2.jar:json-simple-1.1.1.jar:log4j-1.2.16.jar:macro-compat_2.12-1.1.1.jar:macro-compat_2.12-1.1.1.jar:netlogo-6.0.4.jar:parboiled_2.12-2.1.3.jar:parboiled_2.12-2.1.3.jar:picocontainer-2.13.6.jar:picocontainer-2.13.6.jar:rsyntaxtextarea-2.6.0.jar:scala-library-2.12.0.jar:scala-library.jar:scala-parser-combinators_2.12-1.0.4.jar:scala-parser-combinators_2.12-1.0.5.jar:shapeless_2.12-2.3.2.jar:shapeless_2.12-2.3.2.jar"

cd "your-path-to-NetLogo/NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4/app"
java -Xmx1024m -XX:+UseParallelGC -Dfile.encoding=UTF-8 -cp "$CLASSPATH" org.nlogo.app.App
```

Then you can run NetLogo GUI by `sh NetLogo.sh` to start using the GUI.

Similarly, you can run NetLogo3D GUI by:

```text
cd "NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4/app"
java -Dorg.nlogo.is3d=true -jar netlogo-6.0.4.jar
```

Or you can follow the suggestion in `NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4/app/NetLogo3D.cfg`, creating a bash file `NetLogo3D.sh`:

```text
#!/bin/bash

CLASSPATH="args4j-2.0.12.jar:asm-all-5.0.4.jar:asm-all-5.0.4.jar:autolink-0.6.0.jar:behaviorsearch.jar:commons-codec-1.10.jar:commons-logging-1.1.1.jar:config-1.3.1.jar:flexmark-0.20.0.jar:flexmark-ext-autolink-0.20.0.jar:flexmark-ext-escaped-character-0.20.0.jar:flexmark-ext-typographic-0.20.0.jar:flexmark-formatter-0.20.0.jar:flexmark-util-0.20.0.jar:gluegen-rt-2.3.2.jar:httpclient-4.2.jar:httpcore-4.2.jar:httpmime-4.2.jar:jcommon-1.0.16.jar:jfreechart-1.0.13.jar:jhotdraw-6.0b1.jar:jmf-2.1.1e.jar:jogl-all-2.3.2.jar:json-simple-1.1.1.jar:log4j-1.2.16.jar:macro-compat_2.12-1.1.1.jar:macro-compat_2.12-1.1.1.jar:netlogo-6.0.4.jar:parboiled_2.12-2.1.3.jar:parboiled_2.12-2.1.3.jar:picocontainer-2.13.6.jar:picocontainer-2.13.6.jar:rsyntaxtextarea-2.6.0.jar:scala-library-2.12.0.jar:scala-library.jar:scala-parser-combinators_2.12-1.0.4.jar:scala-parser-combinators_2.12-1.0.5.jar:shapeless_2.12-2.3.2.jar:shapeless_2.12-2.3.2.jar"

cd "your-path-to-NetLogo/NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4/app"
java -Xmx1024m -XX:+UseParallelGC -Dfile.encoding=UTF-8 -Dorg.nlogo.is3d=true -cp "$CLASSPATH" org.nlogo.app.App
```

Then, run `sh NetLogo3D.sh` to start NetLogo3D GUI.








