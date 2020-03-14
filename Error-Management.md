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

Each **macro** except `E_P` and `E_FLOAT` which are deprecated, `NB_ERRORS` which is used to allocate memory for messages and `NOTHING`, `DEATH` and `WIN` which are game-states at program termination so it fall in the same function call as those errors, are used in the current version of the program and every single error is linked to a message defined in [env.h](https://github.com/kibotrel/42-Doom/blob/master/incs/env.h). So, when the program encounters an error it uses our [`clean()`](https://github.com/kibotrel/42-Doom/blob/master/srcs/clean/env.c) function prototyped as : 

```C
void    clean(t_env *env, uint8_t error)
```

`env` points to the structure that stores almost everything from our program (defined in [structs.h](https://github.com/kibotrel/42-Doom/blob/master/incs/structs.h) so does the **allocated memory** and the **error message array**. Given an `error` defined in enum `t_status`, `clean()` **frees used memory and display the right message on the standard output** before [`exit()`](http://man7.org/linux/man-pages/man3/exit.3.html) with `error` as parameter. As explained in [README.md](https://github.com/kibotrel/42-Doom/blob/master/README.md) under "Error management" section you can retrieve the termination code using the following command in your shell : 

```Shell
$> echo $?
```

## Error breakdown

### Miscellaneous : 

* **1** : `E_FILENAME`
> Since we read files line by line, we need to avoid files like `/dev/random` or `/dev/null` that have a null or low probability of **newline byte (0x0A)** in them. So every data-file handled by our program must have a ".data" extension.

* **10** : `E_BMP_PARSE` 
> In our graphical output, we use external ressources such as [Windows Bitmaps](https://fr.wikipedia.org/wiki/Windows_bitmap) (.bmp) to get a nicer result. We use our own [BMP Parser](https://github.com/kibotrel/BMP-Parser) to load these files into memory and several errors can occur during this process. If data can't be retrieved through [`bmp_to_array()`](https://github.com/kibotrel/BMP-Parser/blob/master/srcs/core/bmp_to_array.c) a non-zero value is returned this way we know that **the requested asset wasn't loaded and can't be accessed afterwards.** 

* **11** : `E_BKGD` 
> Our program handles few resolutions (**1280x720p**, **1366x768p**, **1440x900p** and **1920x1080p**), the original trigger of this error was if the background asset from the main menu couldn't be loaded, since we changed the way we loaded assets during the development, it is now triggered if **the requested resolution isn't supported by our program.** 

* **12** : `E_MALLOC` 
> [`malloc()`](https://linux.die.net/man/3/malloc) can fail to allocate requested space in memory, due to this fact we must check that the returned address isn't `NULL`. If so, **the program integrity can't be ensured and accessing this memory can lead to [segmentation faults](https://en.wikipedia.org/wiki/Segmentation_fault).**

### SDL2 : 

* **2** : `E_SDL_INIT`
> This project uses [**SDL2**](https://www.libsdl.org/index.php) to get a graphic output. As stated in the API Documentation of [`SDL_Init()`](https://wiki.libsdl.org/SDL_Init), which is the function used to enable a connexion between our program and SDL2, several errors can occur during this process. If so, **connexion to the API isn't made and the program can't use it afterwards**.

* **3** : `E_SDL_WIN`
> As stated in the API Documentation of [`SDL_CreateWindow()`](https://wiki.libsdl.org/SDL_CreateWindow), which is the function used to create a window and get its address, this process can fail. If so, **the program can't have a graphic output**.

* **4** : `E_SDL_WINSURF`
> As stated in the API Documentation of [`SDL_GetWindowSurface()`](https://wiki.libsdl.org/SDL_GetWindowSurface), which is the function to retrieve the address of window's screen data (colors), this process can fail. If so, **the program can't access to the screen data either to modify or display it**.

* **5** : `E_SDL_UPDATE`
> As stated in the API Documentation of [`SDL_UpdateWindowSurface()`](https://wiki.libsdl.org/SDL_UpdateWindowSurface), which is the function to reflect any changes to the surface on the screen, this process can fail. If so, **the screen isn't updated and the last surface changes are possibly lost**.

* **9** : `E_SDL_BLIT`
> As stated in the API Documentation of [`SDL_BlitSurface()`](https://wiki.libsdl.org/SDL_BlitSurface), which is the function to copy data from one surface to another from a given offset, this process can fail. If so, **data isn't pasted on the main surface and is definitely lost**.

### SDL_TTF : 

* **6** : `E_TTF_INIT`
> This project uses [**SDL2_TTF**](https://www.libsdl.org/projects/SDL_ttf/docs/SDL_ttf.html). This is a SDL2 Framework which allow to display text inside windows generated via SDL2. As stated in the API Documentation of [`TTF_Init()`](https://www.libsdl.org/projects/SDL_ttf/docs/SDL_ttf_8.html), which is the function used to enable a connexion between our program and SDL2_TTF, several errors can occur during this process. If so **connexion to the API isn't made and the program can't use it afterwards.**

* **7** : `E_TTF_FONT`
> As stated in the API Documentation of [`TTF_OpenFont()`](https://www.libsdl.org/projects/SDL_ttf/docs/SDL_ttf.html#SEC14), which is the function to load a [True Type Font](https://en.wikipedia.org/wiki/TrueType) (.ttf) to write the requested text using its atlas, this process can fail. If so, **the font can't be used to write text**.

* **8** : `E_TTF_RENDER`
> As stated in the API Documentation of [`TTF_RenderText_Blended()`](https://www.libsdl.org/projects/SDL_ttf/docs/SDL_ttf.html#SEC51), which is the function to write text on a surface, this process can fail. If so, **the requested text isn't copied on a surface and can't be pasted on the screen afterwards**.

### Parsing : 

W.I.P

    E_P,
    E_P_FS_LINE, 14
    E_P_VERTEX,
    E_P_PLAYER,
    E_P_SECTOR,
    E_P_BLANK,
    E_P_NAME,
    E_P_OPEN,
    E_P_GNL,
    E_P_CLOSE,
    E_P_NO_PLAYER,
    E_P_TOTAL,
    E_P_NB_VERTEX,
    E_P_NB_SECTOR,
    E_P_NO_TOTAL,
    E_SDL_THREAD,
    E_AUDIO_DRIVER,
    E_FLOAT,
    E_EDIT_ENTITY,
    E_EDIT_PORTAL,
    E_EDIT_SECTOR,
    E_EDIT_SECT_PORTAL,
    E_EDIT_TEXT,
    E_EDIT_VERTEX,
