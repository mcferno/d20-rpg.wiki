# Build Errors

SDL_SetAlpha SDL_SRCALPHA and SDL_Flip are undefined and do not resolve.

MainGame.cpp

`SDL_SetAlpha( walkableHighlight, SDL_SRCALPHA | SDL_RLEACCEL, 75 );`

`SDL_SetAlpha( targetableHighlight, SDL_SRCALPHA| SDL_RLEACCEL, 75 );`

`SDL_Flip(screen);`