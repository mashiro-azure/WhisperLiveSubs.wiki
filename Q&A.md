## Compiling PyAudio / WASAPI loopback device support
At the time of writing, PyAudio 0.2.14 is the latest version on PyPI. It lacks WASAPI loopback device support as an older version of PortAudio is used. Therefore, if users requires WASAPI loopback device support, once must manually compile PortAudio and PyAudio.
TODO.

## Full-screen subtitles / browser source not updating
Due to how the websockets are programmed, only one of them will be connected to the backend at a time. Therefore, please only open either the /subs endpoint in your browser **OR** the browser source and refresh the page.