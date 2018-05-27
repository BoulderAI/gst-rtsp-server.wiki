Prereqs
`sudo apt-get install libgstrtspserver-1.0 libgstreamer1.0-dev`

Build:
`gcc test-launch.c -o test-launch $(pkg-config --cflags --libs gstreamer-1.0 gstreamer-rtsp-server-1.0)`

Test signal:
`./test-launch "videotestsrc ! omxh265enc ! rtph265pay name=pay0 pt=96"`

Examples for DNNCam:

`./test-launch "nvcamerasrc ! video/x-raw(memory:NVMM), width=1920, height=1080, framerate=30/1 ! omxh265enc ! rtph265pay name=pay0 pt=96"`

`./test-launch "nvcamerasrc ! video/x-raw(memory:NVMM), width=3840, height=2160, framerate=30/1 ! omxh265enc preset-level=3 bitrate=8000000  ! rtph265pay name=pay0 pt=96"`