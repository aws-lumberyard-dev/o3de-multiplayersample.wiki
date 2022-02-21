# Profiling Performance of MultiplayerSample Project
This is a how-to guide on profiling the performance of Multiplayer Sample project using included performance level and PIX profiler for Windows.

## Download and Install

For download and installation of the project, see the setup in the project's [README](./README.md).

## Running Multiplayer Sample's Performance Level

### Step 1. Enable PIX Profiler Support in O3DE

The instructions on enabling PIX profiler support in O3DE can be found [here](https://github.com/o3de/o3de/wiki/CPU-%26-GPU-Debugging-and-Profiling-Tools#pix-cpu--gpu-profiling). In essence, you need to enable `-DLY_PIX_ENABLED=ON` and rebuild the engine.

*Note*: If you are using an installer, you will need to build your own installer with `-DLY_PIX_ENABLED=ON`, since by default PIX is disabled in O3DE installers. On Windows, it can be created by building `INSTALL` target, which will place the installer inside `install` sub-folder of your O3DE repository, such as `c:\git\o3de\install`.

![image](https://user-images.githubusercontent.com/5432499/154865718-96ff9daa-e4a4-4b3b-b313-32050defdbe7.png)


### (Optional) Step 2. Setup Client and Server

*Note*: if you need to change the default level of Multiplayer Sample, then here are the instructions.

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

*Note*: you can also disable graphics by adding `--rhi=null` to the options of the server launcher.

```shell
MultiplayerSample.ServerLauncher.exe --console-command-file=server.cfg --rhi=null
```


### Step 4. Launch a Client
A client can be run with:

```shell
MultiplayerSample.GameLauncher.exe --console-command-file=client.cfg
```

This will connect a client to the local server and start a multiplayer session. You can launch multiple clients for a profiling session.

### Step 5. Launch PIX Profiler

Refer to [Pix Profiler Documentation](https://devblogs.microsoft.com/pix/documentation/) for the getting started guide. Here is the quick guide to using it with O3DE Multiplayer Sample project.

1. Open PIX profiler.

![image](https://user-images.githubusercontent.com/5432499/154865975-7262840d-d6c1-4bc8-9c65-df39aafc1966.png)

2. Open `Select Target Process` and click on `Attach` tab.

![image](https://user-images.githubusercontent.com/5432499/154866015-3dabb7f8-cb09-4d29-8d29-d3d93b8dafe5.png)

4. While Multiplayer Sample Server Launcher is running, find it in the process list.

![image](https://user-images.githubusercontent.com/5432499/154866047-e4a4424e-498b-4b3e-8c11-008648ac2366.png)

5. Disable `For GPU Capture` and click `Attach`.

6. Open `Start Timing Capture`.

![image](https://user-images.githubusercontent.com/5432499/154866589-2db8ed3c-5dcb-4022-93b5-60d433c5ea5e.png)

7. Check off `GPU timings`.
8. Select your sampling rate.
9. Click on the icon next to `Start Timing Capture` to start the capture.

![image](https://user-images.githubusercontent.com/5432499/154866201-712c24ca-9965-4eb2-983d-d309d04a0713.png)


10. When you are ready to analyze the capture, click on the same icon to stop the capture.

![image](https://user-images.githubusercontent.com/5432499/154866260-29a2311e-1d7c-4daa-9194-afc5b571c455.png)

11. A timeline will open with your capture. You can select a time range using mouse left click and then right click on it and select 'Zoom to Selected Range'.

![image](https://user-images.githubusercontent.com/5432499/154866308-3b097cbf-bfbf-4157-a555-90a979104ac5.png)

12. Once you zoom in enough you will find Multiplayer profile markers.

![image](https://user-images.githubusercontent.com/5432499/154866352-f5b46477-eddf-4fec-99d6-725d4e39b053.png)

Here is an example of how a profile marker is added in the code:

```c++
AZ_PROFILE_SCOPE(MULTIPLAYER, "MultiplayerSystemComponent: OnTick");
```




## Configuring `Spawning Perf Test` Level

`Spawning Perf Test` level spawns a number of prefab instances within a given area.

![image](https://user-images.githubusercontent.com/5432499/154868873-1053e9b8-015b-42fa-a76a-b583736e2320.png)



You can configure the behavior of the level using `Test Spawner` entity.

![image](https://user-images.githubusercontent.com/5432499/154866788-7b14cb5c-7f75-422d-b4e0-4fb992457bd7.png)

1. `Network Test Spawner Component` has `MaxLiveCount` and `SpawnPerSecond` properties. They determine the total number of prefab instances to allow and how many of new instances to spawn per second.

![image](https://user-images.githubusercontent.com/5432499/154866821-53104201-09e1-4815-9509-79d58c7ae967.png)

2. `Network Prefab Spawner` on the same entity selects which prefab will be spawned by `Network Test Spawner Component`.

![image](https://user-images.githubusercontent.com/5432499/154866806-2509a75d-dee3-45db-87f0-4fe557561a1d.png)

3. `Box Shape` on the same entity determines the area where `Network Test Spawner Component` will randomly spawn the prefab instances.

![image](https://user-images.githubusercontent.com/5432499/154867567-47674c84-dc44-4cec-9041-47e8f2e876c8.png)





## More Information
* [CPU Debugging and Profiling Tools in O3DE](https://github.com/o3de/o3de/wiki/CPU-%26-GPU-Debugging-and-Profiling-Tools#pix-cpu--gpu-profiling)
* [Pix Profiler Documentation](https://devblogs.microsoft.com/pix/documentation/)


## License

For terms please see the LICENSE*.TXT file at the root of this distribution.
