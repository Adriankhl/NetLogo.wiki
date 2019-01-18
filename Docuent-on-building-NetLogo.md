Since there are too much information in the main wiki page. I would like to document here my personal experience on building, using, and developing NetLogo based on a stable version.

## Some background
OS: Linux Mint 19.1 64bit, (basically same as Ubuntu)

Mathematica: 11.0.1

Target: Build NetLogo 6.0.4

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
git checkout 6.0.4
git checkout -b working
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

The build can be found in `NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4`. However, for some reasons, native binaries in my build including `NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4/NetLogo` doesn't work. To use NetLogo, I have to do:

```text
cd "NetLogo/dist/target/linux-aggregate-universal/NetLogo 6.0.4/app"
java -jar netlogo-6.0.4.jar
```








