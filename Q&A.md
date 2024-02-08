# Compiling PyAudio / WASAPI loopback device support
At the time of writing, PyAudio 0.2.14 is the latest version on PyPI. It lacks WASAPI loopback device support as an older version of PortAudio is used. Therefore, if users requires WASAPI loopback device support, once must manually compile PortAudio and PyAudio.

**Requirements:**
- Visual Studio 2022, with the C++ workload component.

Follow the official instructions from 
- [portaudio](https://files.portaudio.com/docs/v19-doxydocs/tutorial_start.html) **(follow the Visual Studio guide)** and
- PyAudio (compilation instructions are in the source's `INSTALL` file, **follow the "Without VCPKG" section, and ignore the building portaudio part**).

## During Compilation
- **portaudio**, compiling should be easy, as long as you pay attention to the guide. 

- **PyAudio**, several things should be changed according to your environment.
  - Be careful with your `-I`, `-L` and `-l` arguments. They should point to your portaudio directories. 
  - If you're following the portaudio's Visual Studio Guide, you should put "portaudio_x64" in the `-l` argument.
  - If you're facing LNK2001 / LNK1120: unresolved externals, check if it's using the wrong linker, especially when you're on a 64-bit system.
      - Example: `'...\\bin\\HostX86\\x86\\link.exe' failed with exit code 1120`

    If so, you can fix this by compiling PyAudio again but with an extra argument `--plat-name=win-amd64`. (Hopefully)
  - When building the wheel, you might see `invalid command bdist_wheel`. To solve this, install the Python package `wheel`, either by making a virtual environment in the PyAudio's folder, or use the WhisperLiveSubs's venv, and invoke `pip install wheel`.

## After Compilation
You should now have a `.whl` file in your PyAudio's "dist" folder.

You can now install the new PyAudio library.
1. Go back to WhisperLiveSubs's folder, activate the virtual environment, like step 4 in the setup guide.
2. Enter `pip uninstall PyAudio`, and confirm when prompted.
3. Enter `pip install compiled_PyAudio_wheel.whl`. (TIP: you can drag and drop the wheel file directly onto the terminal to insert its path.)
4. Copy your compiled `portaudio_x64.dll` to your PyAudio library folder (venv/Lib/site-packages/pyaudio).
4. You should now have WASAPI loopback device support. 👍

# Full-screen subtitles / browser source not updating
Due to how the websockets are programmed, only one of them will be connected to the backend at a time. Therefore, please only open either the /subs endpoint in your browser **OR** the browser source and refresh the page.