# Profiling Performance of MultiplayerSample Project
A how-to guide on profiling the performance of Multiplayer Sample project using included performance level and PIX profiler for Windows.

## Download and Install

For download and installation of the project, see the setup in the project's [README](./README.md).

## Running Multiplayer Sample's Performance Level

### Step 1. Enable PIX Profiler Support in O3DE

The instructions on enabling PIX profiler support in O3DE can be found [here](https://github.com/o3de/o3de/wiki/CPU-%26-GPU-Debugging-and-Profiling-Tools#pix-cpu--gpu-profiling).

### Step 2. Setup Client and Server

Under project root, there should be 2 files: client.cfg and server.cfg. File client.cfg should contain:

```shell
connect
```

File server.cfg should contain:

```shell
host
LoadLevel Levels/SpawningPerfTest/SpawningPerfTest.spawnable
```

If these cfg files are not present, create them as they will be used to when launching server and client launchers.

### Step 3. Launch the Server

A server can be run as follows:

```shell
MultiplayerSample.ServerLauncher.exe --console-command-file=server.cfg
```

*Note*: you can also add `--rhi=null` to the options of the server launcher if you wish to disable graphical sub-system of the engine.


### Step 4. Launch a Client
A client can be run with:

```shell
MultiplayerSample.GameLauncher.exe --console-command-file=client.cfg
```

This will connect a client to the local server and start a multiplayer session. You can launch multiple clients for a profiling session.

### Step 5. Launch PIX Profiler

TODO


## More Information
* [CPU Debugging and Profiling Tools in O3DE](https://github.com/o3de/o3de/wiki/CPU-%26-GPU-Debugging-and-Profiling-Tools#pix-cpu--gpu-profiling)

## License

For terms please see the LICENSE*.TXT file at the root of this distribution.
