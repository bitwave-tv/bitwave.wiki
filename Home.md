Welcome to the BitWave wiki!

## Restream (Relay) RTMP to other Services

```bash
$ ffmpeg -analyzeduration 0 -stimeout 1000000 -i rtmp://stream.bitwave.tv/live/dispatch -c:a copy -c:v copy -f flv "rtmp://a.rtmp.youtube.com/live2/xxxx-xxxx-xxxx-xxxx"
```
