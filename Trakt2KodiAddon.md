# Add-on Endpoints

## Output format 1

**Open movie:** 
```
plugin://<addon_id>/?mode=get_sources&video_type=<Video_type>&trakt_id=<trakt_id>&year=<year>&title=<title>
```

**Play movie:** 
```
plugin://<addon_id>/?mode=autoplay&video_type=<Video_type>&trakt_id=<trakt_id>&year=<year>&title=<title>
```

**Open show:** 
```
plugin://<addon_id>/?mode=seasons&fanart=DefaultVideo.png&trakt_id=<trakt_id>&year=<year>&title=<tvshowtitle>
```

**Open season:** 
```
plugin://<addon_id>/?mode=episodes&season=<season>&trakt_id=<show_id>
```

**Open episode:** 
```
plugin://<addon_id>/?mode=get_sources&video_type=<Video_type>&season=<season>&episode=<episode>&trakt_id=<trakt_id>&year=<year>&ep_airdate=<first_aired>&title=<tvshowtitle>&ep_title=<title>
```

**Play episode:** 
```
plugin://<addon_id>/?mode=autoplay&video_type=<Video_type>&season=<season>&episode=<episode>&trakt_id=<trakt_id>&year=<year>&ep_airdate=<first_aired>&title=<tvshowtitle>&ep_title=<title>
```

------

## Output format 2

**Open movie:** 
```
plugin://<addon_id>/?mode=open&video_type=<video_type>&trakt_id=<trakt_id>
```

**Play movie:** 
```
plugin://<addon_id>/?mode=play&video_type=<video_type>&trakt_id=<trakt_id>
```

**Open show:** 
```
plugin://<addon_id>/?mode=open&video_type=<video_type>&trakt_id=<trakt_id>
```

**Open season:** 
```
plugin://<addon_id>/?mode=open&video_type=<video_type>&season=<season>&trakt_id=<season_id>
```

**Open episode:** 
```
plugin://<addon_id>/?mode=open&video_type=<video_type>&season=<season>&episode=<episode>&show_id=<trakt_id>&trakt_id=<trakt_id>
```

**Play episode:** 
```
plugin://<addon_id>/?mode=play&video_type=<video_type>&season=<season>&episode=<episode>&show_id=<trakt_id>&trakt_id=<trakt_id>
```

------

## Output format 3

**Open movie:** 
```
plugin://<addon_id>/?action=sources&imdb=<imdb_id>&year=<year>&title=<title>&premiered=<release_date>&meta={year: <year>, title: <title>, premiered: <release_date>, poster: DefaultVideoCover.png, fanart: DefaultVideo.png, thumb: DefaultVideo.png, banner: DefaultVideo.png}
```

**Play movie:** 
```
plugin://<addon_id>/?action=alterSources&url=plugin://<addon_id>/?action=play&imdb=<imdb_id>&year=<year>&title=<title>&meta={title: <title>, premiered: <release_date>, poster: DefaultVideoCover.png}
```

**Open show:** 
```
plugin://<addon_id>/?action=seasons&imdb=<imdb_id>&tvdb=<tvdb>&year=<year>&tvshowtitle=<tvshowtitle>
```

**Open season:** 
```
plugin://<addon_id>/?action=episodes&imdb=<imdb_id>&tvdb=<tvdb>&year=<year>&season=<season>&tvshowtitle=<tvshowtitle>
```

**Open episode:** 
```
plugin://<addon_id>/?action=sources&imdb=<imdb_id>&tvdb=<tvdb>&year=<year>&tvshowtitle=<tvshowtitle>&episode=<episode>&season=<season>&meta={year: <year>, tvshowtitle: <tvshowtitle>, title: <title>, premiered: <first_aired>, episode: <episode>, season: <season>, poster: DefaultVideoCover.png, fanart: DefaultVideo.png, thumb: DefaultVideo.png, banner: DefaultVideo.png}
```

**Play episode:** 
```
plugin://<addon_id>/?action=alterSources&url=plugin://<addon_id>/?action=play&imdb=<imdb_id>&tvdb=<tvdb>&year=<year>&tvshowtitle=<tvshowtitle>&episode=<episode>&season=<season>&meta={year: <year>, tvshowtitle: <tvshowtitle>, title: <title>, episode: <episode>, season: <season>, premiered: <first_aired>, thumb: DefaultVideo.png}
```

------

## Output format 4

**Open movie:** 
```
plugin://<addon_id>/?mode=findsource&media=movies&trakt_id=<trakt_id>&name=<title> (<year>)&movie_title=<title>&thumb=DefaultVideoCover.png
```

**Play movie:** 
```
plugin://<addon_id>/?mode=findsource&media=movies&trakt_id=<trakt_id>&name=<title> (<year>)&movie_title=<title>&thumb=DefaultVideoCover.png
```

**Open show:** 
```
plugin://<addon_id>/?mode=find_season&media=shows&trakt_id=<trakt_id>&name=<tvshowtitle> (<year>)&movie_title=<tvshowtitle>&thumb=DefaultVideoCover.png
```

**Open season:** 
```
plugin://<addon_id>/?mode=find_episode&media=shows&trakt_id=<trakt_id>&name=Season <season>&movie_title=<tvshowtitle> (<year>)&thumb=DefaultVideoCover.png
```

**Open episode:** 
```
plugin://<addon_id>/?mode=findsource&media=shows&trakt_id=<trakt_id>&name=S<season>E<episode> <title>&movie_title=<tvshowtitle> (<year>)&thumb=DefaultVideo.png
```

**Play episode:** 
```
plugin://<addon_id>/?mode=findsource&media=shows&trakt_id=<trakt_id>&name=S<season>E<episode> <title>&movie_title=<tvshowtitle> (<year>)&thumb=DefaultVideo.png
```

------

## Output format 5

**Open movie:** 
```
plugin://<addon_id>/?mode=get_movie_sources&trakt_id=<trakt_id>&tmdb_id=<tmdb_id>&imdb_id=<imdb_id>&year=<year>&title=<title>
```

**Play movie:** 
```
plugin://<addon_id>/?mode=play_movie&rand=<random_number>&trakt_id=<trakt_id>&tmdb_id=<tmdb_id>&imdb_id=<imdb_id>&year=<year>&title=<title>
```

**Open show:** 
```
plugin://<addon_id>/?mode=season_list&trakt_id=<trakt_id>&tmdb_id=<tmdb_id>&imdb_id=<imdb_id>&slug=<slug>&fanart=DefaultVideo.png
```

**Open season:** 
```
plugin://<addon_id>/?mode=episode_list&trakt_id=<trakt_id>&season_id=<season_id>&season=<season>&imdb_id=<imdb_id>&slug=<slug>&fanart=DefaultVideo.png
```

**Open episode:** 
```
plugin://<addon_id>/?mode=get_episode_sources&trakt_id=<trakt_id>&tmdb_id=<tmdb_id>&imdb_id=<imdb_id>&year=<year>&showtitle=<tvshowtitle>&season=<season>&episode=<episode>&display=<season>.<episode> <title>
```

**Play episode:** 
```
plugin://<addon_id>/?mode=play_episode&rand=<random_number>&trakt_id=<trakt_id>&tmdb_id=<tmdb_id>&imdb_id=<imdb_id>&year=<year>&showtitle=<tvshowtitle>&season=<season>&episode=<episode>&display=<season>.<episode> <title>
```
