# Environment Setup

To install the emulator you will first need to set up [emscripten](https://emscripten.org/docs/getting_started/downloads.html). Once you have gone to the setup go into the emscripten directory:

```
cd ./emsdk/upstream/emscripten
```

Once you are in the directory, create an output directory, clone the repository and cd into the repository root directory:

```
mkdir output
git clone https://github.com/Kasimir123/DOS-Emulator.git
cd DOS-Emulator
```

# Local Testing

## Building the project

To test locally you will need build the project and then copy the index.html from the repository into the output folder. While in the emscripten directory run:

```
cp -r ./DOS-Emulator/* ./output/
./emcc -o ./output/index.html -s FETCH=1 -s ASYNCIFY -s NO_EXIT_RUNTIME=0 ./DOS-Emulator/src/main.cpp ./DOS-Emulator/src/emulator.cpp
cp ./DOS-Emulator/index.html ./output/index.html
```

## Running local web server

Once the project is built you will need to run a web server so that everything can be loaded:

```
cd ./output
python3 -m http.server
```

