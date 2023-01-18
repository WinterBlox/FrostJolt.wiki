* Warning: This Wiki Page covers content that is in an alpha/unstable state. It is better to use one of the stable releases until a finished release of it comes out.

FrostJolt's Wrapper is incredibly simple to set up, alongside the Library itself, and only requires a single line of code.

In a create event of whatever object you want to use the library in, paste this line of code:
```gml
gj = new FrostJolt();
```

That is quite literally all you have to do to set up FrostJolt's Wrapper. You don't even have to call the variable `gj`, either! You can call the variable whatever you want. From there, you can use it in the same way you would use normal functions. For example:
```gml
gj_trophies_unlock("WinterBloxGames", "abc123", "123456");
```
...becomes...
```gml
gj.trophy.unlock("WinterBloxGames", "abc123", "123456");
```
Some of the wrapper's functions are named differently, for example:
```gml
gj_ds_fetch("test");
// and...
gj_ds_set("test", "abcdefg");
```
...become...
```gml
gj.datastore.read("test");
// and...
gj.datastore.write("test", "hijklmnop");
```

For trophy functions, things go a little differently. Instead of calling one function to filter for trophies, you can instead provide a member of FJ_TROPHY_FETCH_FILTER as an optional argument!

```gml
gj_trophies_fetch_unachieved("WinterBloxGames", "abc123");
// and...
gj_trophies_fetch_specific("WinterBloxGames", "abc123", "123456");
```
...become...
```gml
gj.trophy.fetch("WinterBloxGames", "abc123", FJ_TROPHY_FETCH_FILTER.UNACHIEVED);
// and...
gj.trophy.fetch("WinterBloxGames", "abc123", FJ_TROPHY_FETCH_FILTER.SPECIFIC, "123456");
```

Of course, using the wrapper is completely optional and you can still use the regular ol' functions if you so desire.