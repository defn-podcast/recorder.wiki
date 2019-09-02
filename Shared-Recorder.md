## Scope

A desktop app and server for podcast hosts and guests to record their voice and save the recordings to a shared location for mixing.

## UX Goals
- Simple and intuitive to use
- Minimal options, surfaced when needed
- Sufficient feedback to the user so that they ‘know’ their audio setup is working locally
- Shared status so that all participants have confidence that the group setup is working

## Features
Create a podcast episode
- something like a chat room / channel
- Each episode can be joined using the episode link

Join the episode as guest / host
- Host must authenticate
- Min one host per cast, enables S3 uploads

Approve joiner (hosts only)

Test mic
- Ensure that input waveform is healthy
- Silence test to check static levels
- Enable hardware selection
- Provide waveform feedback / diagnostics / notes

Start recording

Clap
- Host feature to mark a synchronisation point for the group
 - will probably be some metadata that the client can save in the waveform file.

Stop recording

Upload recording
- possible enhancement: we could stream the file as the podcast is in flight and remove the need for this extra step

Status of each participant is visible to the others
- Recording / not
- Health of waveform (green / amber / red … or fancier)

## Notes / design choices
Will we give the server any powers? My vote is yes
- At least one host is needed per cast to permit upload of recordings
- the upload destination should be pluggable
- Logins / social logins needed for the hosts

Alternatively only use server to coordinate / share status with 100% anonymity?
- Less risk if server is compromised, more fragmented workflow

## Deployment target
Workstation / PC application

## Platforms
MacOS & Linux

## Implementation

### UI CLJS on Electron?
- Would be nice to motivate contributions from other CLJS developers
- Depends on FFI options into lower layers

### Gain
- Hardware gain is the best way to obtain a decent quality input  (Wouter is the expert here)
- How do we ensure gain is properly set x-platform?

### Shared drive
- S3
- Dropbox ?
- Google Drive ?

### How to unite the UI?
- Browser?
- X-Platform audio library?
- Common protocols with integration to per platform tools?

Example nodejs apps
https://github.com/ashishbajaj99/mic (uses alsa and sox)
https://github.com/ramirezd42/node-audio (uses Labsound)

### Browser (preferred!!)
- WebAudio has most of what we need

- https://github.com/mattdiamond/Recorderjs

- https://github.com/Jam3/audiobuffer-to-wav

The latter can use 32bit floats to remove any waveform clipping

## Lower level tools

If for some reason the web audio fails us, we can look to integrate lower level tools

### X-Platform Libs / Tools
#### JUCE
- Audio library 
- Restrictive license for commercial products (does not affect us)
- C++
- https://github.com/WeAreROLI/JUCE 

#### LabSound
- Audio library that talks to per platform system libs
- BSD License
- C++
- https://github.com/LabSound/LabSound

#### FFMPEG
- Audio and video library
- GPL 2.1 license 
- C
- Pre-compiled binaries https://github.com/vot/ffbinaries-node

### Per platform

#### Linux
- ALSA https://www.alsa-project.org/wiki/Main_Page 
- Pulse https://gavv.github.io/articles/pulseaudio-under-the-hood/ 

#### macOS
- SOX https://sourceforge.net/projects/sox/
 - Of note, who knew sourceforge was still alive?