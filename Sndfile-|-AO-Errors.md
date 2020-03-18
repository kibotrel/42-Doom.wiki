* **29** : `E_AUDIO_DRIVER`
> As stated in the API Documentation of [`ao_default_driver_id()`](https://www.xiph.org/ao/doc/ao_default_driver_id.html), which is the function that retrieves the default live output audio driver ID, this process can fail. If so, **there isn't any usable audio output device.**

* **38** : `E_AUDIO_OPEN`
> As stated in the API Documentation of [`sf_open()`](http://www.mega-nerd.com/libsndfile/api.html#open), which is a function that replicate [`open()`](http://man7.org/linux/man-pages/man2/open.2.html) for audio streams, this process can fail. If so, **the given file can't be opened and used afterwards.**

* **39** : `E_AUDIO_CLOSE`
> As stated in the API Documentation of [`sf_close()`](http://www.mega-nerd.com/libsndfile/api.html#close), which is a function that replicate [`close()`](http://man7.org/linux/man-pages/man2/close.2.html) for audio streams, this process can fail. If so, **the given file can't be closed.**

* **40** : `E_DEVICE_OPEN`
> As stated in the API Documentation of [`ao_open_live()`](https://www.xiph.org/ao/doc/ao_open_live.html), which is the fonction to open a live playback audio device, this process can fail. If so, **no audio output is possible.**

* **41** : `E_DEVICE_CLOSE`
> As stated in the API Documentation of [`ao_close()`](https://www.xiph.org/ao/doc/ao_close.html), which is the function that closes the audio device and free related memory, this process can fail. If so, **the given device can't be closed.**