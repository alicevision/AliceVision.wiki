Note: At the moment the snapshot does not work properly. It will be fixed with the merge of [this PR](https://github.com/alicevision/AliceVision/pull/776) In the meantime you can use this working snapshot from [March 2020](https://github.com/natowi/meshroom_external_plugins/releases/download/av-dev2020.0.1/alicevision2020.0.1Win64.zip)
This snapshot can directly be used from the cli, but does not work with latest Meshroom devbuild.

Building AliceVision on Windows can be complicated.
If you need the most recent Alicevision build or want to test a new Pull Request / Commit, you can download pre-build snapshot binaries from the appveyor build Artifacts tab. The ZIP archive includes .exe, .dll, .lib, .exp files.

Note: **Snapshot builds are intended for developers and testers and should be considered unstable.**
For this reason, Snapshots are not officially supported and subject to change.
You can find the latest [official, stable release here](https://github.com/alicevision/AliceVision/releases).

To get a _snapshot build from a commit within a open Pull Request_, click on the green check mark next to the commit id (continuous-integration/appveyor/pr — AppVeyor build succeeded .... Details), click on Details and go to the Artifacts tab. If you find bugs in a PR, please report them directly in the corresponding PR discussions.

To get the latest _develop snapshot build_ go to the [AliceVision develop repository](https://github.com/alicevision/AliceVision) and click on the green check mark and click on Details:

![appv](https://user-images.githubusercontent.com/8138537/78066015-7ac05300-7394-11ea-9026-ee0c009988a5.JPG)

On the Appveyor page go to the Artifacts tab:
![appv2](https://user-images.githubusercontent.com/8138537/78066009-7a27bc80-7394-11ea-8b13-f359d16f2312.JPG)


**QA**

_Q: Why don´t you push Snapshot builds for AliceVision_develop to the Github Releases tab?_

A: We don´t want to have hundreds of different releases with minor changes.

_Q: Why is the Snapshot xy missing?_

A: The build could be pending (yellow), failed (red) or has been deleted. Artifacts older than 6 months are automatically deleted

_Q: Will there be Snapshot builds for Linux/OSX?_

A: Linux: maybe OSX: unlikely (But you are welcome to contribute a travis/appveyor setup file)

_Q: The Snapshot build does not work with Meshroom_

A: You need a Meshroom build that is compatible with your AliceVision build. Use the latest develop builds from Alicevision, Meshroom, qtplugins,... If this does not work for you, please use the official release.
We are working on snapshot builds for Meshroom and the plugins, too.

_Q: SensorDatabase / VocTree is missing_

A: These files are not included in Snapshot builds.
* sensor database: a text database of sensor width per camera model.
Provided in AliceVision source tree: {ALICEVISION_ROOT}/src/aliceVision/sensorDB/cameraSensors.db
* voctree (optional): for larger datasets (>200 images), greatly improves image matching performances.
It can be downloaded [here](https://gitlab.com/alicevision/trainedVocabularyTreeData/raw/master/vlfeat_K80L3.SIFT.tree).

---

Once there a snapshot builds available for all Meshroom components, they can be arranged into the following struture:

> # Meshroom standalone structure
>
> - Meshroom/
>
>    - Meshroom    # main executable
>    - COPYING.md  # Meshroom COPYING file
>
>    - aliceVision/
>        - bin/    # runtime bundled binaries (windows: exe + libs, unix: executables)
>        - lib/    # runtime bundled libraries (unix: libs)
>        - share/  # resource files
>            - aliceVision/
>                - COPYING.md         # AliceVision COPYING file
>                - cameraSensors.db   # sensor database
>                - vlfeat_K80L3.tree  # [voctree file](https://gitlab.com/alicevision/trainedVocabularyTreeData/raw/master/vlfeat_K80L3.SIFT.tree)
> - lib/      # Python lib folder
> - qtPlugins/
>    - imageformats
>        - QtOIIOPlugin dll/lib
>    - qml
>        - AlembicEntity
>            - alembicEntityQmlPlugin dll/lib
>        - AliceVision
>            - qtAliceVisionPlugin dll/lib
>        - DepthMapEntity
>            - depthMapEntityQmlPlugin dll/lib