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

Each **macro** except `E_P`, `E_P_NAME`, `E_FLOAT`, `E_EDIT_ENTITY`, `E_EDIT_PORTAL`, `E_EDIT_SECTOR`, `E_EDIT_SECT_PORTAL`, `E_EDIT_TEXT` and `E_EDIT_VERTEX`
 which are deprecated, `NB_ERRORS` which is used to allocate memory for messages and `NOTHING`, `DEATH` and `WIN` which are game-states at program termination so they fall in the same function call as those errors, are used in the current version of the program and every single error is linked to a message defined in [env.h](https://github.com/kibotrel/42-Doom/blob/master/incs/env.h). So, when the program encounters an error it uses our [`clean()`](https://github.com/kibotrel/42-Doom/blob/master/srcs/clean/env.c) function prototyped as : 

```C
void    clean(t_env *env, uint8_t error)
```

`env` points to the structure that stores almost everything from our program (defined in [structs.h](https://github.com/kibotrel/42-Doom/blob/master/incs/structs.h)) so does the **allocated memory** and the **error message array**. Given an `error` defined in enum `t_status`, `clean()` **frees used memory and display the right message on the standard output** before [`exit()`](http://man7.org/linux/man-pages/man3/exit.3.html) with `error` as parameter. As explained in [README.md](https://github.com/kibotrel/42-Doom/blob/master/README.md#error-management), you can retrieve the termination code using the following command in your shell : 

```Shell
$> echo $?
```
In the following sections each individual error is formatted as : 
* **ERROR_CODE** : `ERROR_NAME`
> Description

Click on the sub-category name to be redirected by the related errors.

## Error breakdown

### [SDL2 / SDL_TTF :](https://github.com/kibotrel/42-Doom/wiki/SDL2-%7C--SDL_TTF-Errors)
> This project uses [**SDL2**](https://www.libsdl.org/index.php) to get a graphic output and [**SDL2_TTF**](https://www.libsdl.org/projects/SDL_ttf/docs/SDL_ttf.html), a SDL2 Framework which allow to display text inside windows generated via SDL2. In some cases we need to protect these function's returned values to avoid any problem.

### [Sndfile / AO :](https://github.com/kibotrel/42-Doom/wiki/Sndfile-%7C-AO-Errors) 
> On top of graphic output we wanted to add somewhat of an audio atmosphere. To accomplish the goal we used [**sndfile**](http://www.mega-nerd.com/libsndfile/) to retrieve critical informations or [Waveform](https://en.wikipedia.org/wiki/WAV) (.wav) audio streams and [**ao**](https://www.xiph.org/ao/) to playback buffered frequencies. Like for **SDL2** and **SDL_TTF** we need to protect some functions so that the program's execution goes smoothly.

### [Parsing :](https://github.com/kibotrel/42-Doom/wiki/Parsing-Errors) 
> Since our map is a plain text file (example map available [here](https://github.com/kibotrel/42-Doom/blob/master/maps/island_basement.data)), we must ensure that a lot of data in it is valid at some point during the parsing because the user is able to modify the map data itself. See our [map format](https://github.com/kibotrel/42-Doom/wiki/Map-Format) to fix the following errors by hand.

### [Miscellaneous :](https://github.com/kibotrel/42-Doom/wiki/Miscellaneous-Errors)
> The corresponding errors are either common or don't directly concern our source-code but need to be handled nonetheless to ensure the process integrity.

