## Introduction

This section is meant to explain our error codes and why they were triggered in the first place ! First, they are defined in an enum from [enums.h](https://github.com/kibotrel/42-Doom/blob/master/incs/enums.h) as : 

```C
typedef enum    e_status
{
    NOTHING,
    ...
    NB_ERRORS
}               t_status;
```

Each **macro** except `E_P`, `E_P_NAME` and `E_FLOAT` which are deprecated, `NB_ERRORS` which is used to allocate memory for messages and `NOTHING`, `DEATH` and `WIN` which are game-states at program termination so they fall in the same function call as those errors, are used in the current version of the program and every single error is linked to a message defined in [env.h](https://github.com/kibotrel/42-Doom/blob/master/incs/env.h). So, when the program encounters an error it uses our [`clean()`](https://github.com/kibotrel/42-Doom/blob/master/srcs/clean/env.c) function prototyped as : 

```C
void    clean(t_env *env, uint8_t error)
```

`env` points to the structure that stores almost everything from our program (defined in [structs.h](https://github.com/kibotrel/42-Doom/blob/master/incs/structs.h) so does the **allocated memory** and the **error message array**. Given an `error` defined in enum `t_status`, `clean()` **frees used memory and display the right message on the standard output** before [`exit()`](http://man7.org/linux/man-pages/man3/exit.3.html) with `error` as parameter. As explained in [README.md](https://github.com/kibotrel/42-Doom/blob/master/README.md) under "Error management" section you can retrieve the termination code using the following command in your shell : 

```Shell
$> echo $?
```

## Error breakdown

### Miscellaneous : 

* **10** : `E_BMP_PARSE` 
> In our graphical output, we use external ressources such as [Windows Bitmaps](https://fr.wikipedia.org/wiki/Windows_bitmap) (.bmp) to get a nicer result. We use our own [BMP Parser](https://github.com/kibotrel/BMP-Parser) to load these files into memory and several errors can occur during this process. If data can't be retrieved through [`bmp_to_array()`](https://github.com/kibotrel/BMP-Parser/blob/master/srcs/core/bmp_to_array.c) a non-zero value is returned this way we know that **the requested asset wasn't loaded and can't be accessed afterwards.** 

* **11** : `E_BKGD` 
> Our program handles few resolutions (**1280x720p**, **1366x768p**, **1440x900p** and **1920x1080p**), the original trigger of this error was if the background asset from the main menu couldn't be loaded, since we changed the way we loaded assets during the development, it is now triggered if **the requested resolution isn't supported by our program.** 

* **12** : `E_MALLOC` 
> [`malloc()`](https://linux.die.net/man/3/malloc) can fail to allocate requested space in memory, due to this fact we must check that the returned address isn't `NULL`. If so, **the program integrity can't be ensured and accessing this memory can lead to [segmentation faults](https://en.wikipedia.org/wiki/Segmentation_fault).**

* **28** : `E_THREAD`
> To get a higher frame-rate, our program uses [`libpthread`](https://pubs.opengroup.org/onlinepubs/007904975/basedefs/pthread.h.html) to parallelize graphic and audio computations. As stated by the man page of [`pthread_create()`](http://man7.org/linux/man-pages/man3/pthread_create.3.html), which is the function to create a new thread, this process can fail. If so, **the thread isn't created and can't be used afterwards.**


### SDL2 / SDL_TTF : 

This project uses [**SDL2**](https://www.libsdl.org/index.php) to get a graphic output and [**SDL2_TTF**](https://www.libsdl.org/projects/SDL_ttf/docs/SDL_ttf.html), a SDL2 Framework which allow to display text inside windows generated via SDL2.

* **2** : `E_SDL_INIT`
> As stated in the API Documentation of [`SDL_Init()`](https://wiki.libsdl.org/SDL_Init), which is the function used to enable a connexion between our program and SDL2, several errors can occur during this process. If so, **connexion to the API isn't made and the program can't use it afterwards.**

* **3** : `E_SDL_WIN`
> As stated in the API Documentation of [`SDL_CreateWindow()`](https://wiki.libsdl.org/SDL_CreateWindow), which is the function used to create a window and get its address, this process can fail. If so, **the program can't have a graphic output.**

* **4** : `E_SDL_WINSURF`
> As stated in the API Documentation of [`SDL_GetWindowSurface()`](https://wiki.libsdl.org/SDL_GetWindowSurface), which is the function to retrieve the address of window's screen data (colors), this process can fail. If so, **the program can't access to the screen data either to modify or display it.**

* **5** : `E_SDL_UPDATE`
> As stated in the API Documentation of [`SDL_UpdateWindowSurface()`](https://wiki.libsdl.org/SDL_UpdateWindowSurface), which is the function to reflect any changes to the surface on the screen, this process can fail. If so, **the screen isn't updated and the last surface changes are possibly lost.**

* **6** : `E_TTF_INIT`
> As stated in the API Documentation of [`TTF_Init()`](https://www.libsdl.org/projects/SDL_ttf/docs/SDL_ttf_8.html), which is the function used to enable a connexion between our program and SDL2_TTF, several errors can occur during this process. If so **connexion to the API isn't made and the program can't use it afterwards.**

* **7** : `E_TTF_FONT`
> As stated in the API Documentation of [`TTF_OpenFont()`](https://www.libsdl.org/projects/SDL_ttf/docs/SDL_ttf.html#SEC14), which is the function to load a [True Type Font](https://en.wikipedia.org/wiki/TrueType) (.ttf) to write the requested text using its atlas, this process can fail. If so, **the font can't be used to write text.**

* **8** : `E_TTF_RENDER`
> As stated in the API Documentation of [`TTF_RenderText_Blended()`](https://www.libsdl.org/projects/SDL_ttf/docs/SDL_ttf.html#SEC51), which is the function to write text on a surface, this process can fail. If so, **the requested text isn't copied on a surface and can't be pasted on the screen afterwards.**

* **9** : `E_SDL_BLIT`
> As stated in the API Documentation of [`SDL_BlitSurface()`](https://wiki.libsdl.org/SDL_BlitSurface), which is the function to copy data from one surface to another from a given offset, this process can fail. If so, **data isn't pasted on the main surface and is definitely lost.**

### Sndfile / AO : 

E_AUDIO_DRIVER,29

E_AUDIO_OPEN,38

E_AUDIO_CLOSE,39

E_DEVICE_OPEN,40

E_DEVICE_CLOSE,41

### Parsing : 

Since our map is a plain text file (example map available [here](https://github.com/kibotrel/42-Doom/blob/master/maps/island_basement.data)), we must ensure that a lot of data in it is valid at some point during the parsing because the user is able to modify the map data itself. See our [map format]() to fix the following errors by hand.

* **1** : `E_FILENAME`
> Since we read files line by line, we need to avoid files like `/dev/random` or `/dev/null` that have a null or low probability of **newline byte (0x0A)** in them. So **every data-file handled by our program must have a ".data" extension.**

* **14** : `E_P_FS_LINE`
> This error is triggered when **the header information of the map isn't correctly formatted.**

* **15** : `E_P_VERTEX`
> This error is triggered when **one misformatted vertex declaration is encountered.**

* **16** : `E_P_PLAYER`
> This error is triggered when **the player location is misformatted.**

* **17** : `E_P_SECTOR`
> This error is triggered when **one misformatted sector declaration is encountered.**

* **18** : `E_P_BLANK`
> This error is triggered when **one non-informative line (either a blank one or a comment) contains junk bytes.**

* **20** : `E_P_OPEN`
> This error is triggered when [`open()`](http://man7.org/linux/man-pages/man2/open.2.html) **failed to retrieve the filedescriptor of the given file.**

* **21** : `E_P_GNL`
> [`ft_get_next_line()`](https://github.com/kibotrel/42-Libft/blob/master/srcs/file/ft_get_next_line.c) is our own function to read on filedescriptors line by line, this process can fail at different levels and need to be handled to avoid segmentation faults afterwards. If this error occurs it means that **the requested line couldn't be retrieved from the given filedescriptor.**

* **22** : `E_P_CLOSE`
> This error is triggered when [`close()`](http://man7.org/linux/man-pages/man2/close.2.html) **failed close the given file.**

* **23** : `E_P_NO_PLAYER`
> This error is triggered when **the player location is incorrect.**

* **24** : `E_P_TOTAL`
> This error is triggered when **the amount of vertices is invalid (e.g negative or null).**

* **25** : `E_P_NB_VERTEX`
> This error is triggered when **either the amount of vertices isn't enough to build a polygon or doesn't match the map header information.

* **26** : `E_P_NB_SECTOR`
> This error is triggered when **the amount of sectors doesn't match the map header information.**

* **27** : `E_P_NO_TOTAL`
> This error is triggered when **the "total" line is missing from the parsed map, critical informations within it makes the building process impossible.**

### Editor : 

E_EDIT_ENTITY,31

E_EDIT_PORTAL,32

E_EDIT_SECTOR,33

E_EDIT_SECT_PORTAL,34

E_EDIT_TEXT,35

E_EDIT_VERTEX,36

