# Recommended Plugins (VS 2017 Community Edition)
* [CodeMaid](http://www.codemaid.net/) - Provides a function list and code cleaning tools
* [CppTripleSlash](https://marketplace.visualstudio.com/items?itemName=tcbhat.CppTripleSlash-xmldoccommentsforc) - Provides a shortcut for auto-generating comment blocks we can use for our documentation

# Useful Links #
* [Gorilla Audio Documentation](https://drive.google.com/drive/u/0/folders/0BxiQb1xV09bFSmlhYTJYRVdlUlk)
* [Allegro Documentation](https://liballeg.org/stabledocs/en/allegro.html)
* [Sol3 Documentation (our potential future luabinding solution)](https://sol2.readthedocs.io/en/latest/index.html)
* [Old CC Version Lua Data Objects](http://wiki.datarealms.com/LuaDocs/Index)

# Useful Information
* *C++ Version:* C++98
* *Allegro Version:* 4.4.2.1

# Important Build Information and Limitations
* Linux and MacOS builds are not currently directly supported. There are various projects to build for linux which seem to have been successful. See CCOSS forks for more details.

* All source and binary dependencies required to build the project are included.

* This version uses a slightly modified version of Allegro. The only difference from the original is a custom window borderless mode implemented to fix fullscreen issues. If you're gonna rebuild Allegro you'll probably need to disable custom calls in FrameMan.