# Recommended VS 2019 Plugins
* [SonarLint](https://marketplace.visualstudio.com/items?itemName=SonarSource.SonarLintforVisualStudio2019) - Provides a great integrated Linter to point out code smells and errors, there are currently tons of them in the codebase!
* [CppTripleSlash](https://marketplace.visualstudio.com/items?itemName=tcbhat.CppTripleSlash-xmldoccommentsforc) - Provides a shortcut for auto-generating comment blocks we can use for our documentation. (NOTE - this is built into VS 2019 now, but still useful for 2017)
* [Double-Click Maximize](https://marketplace.visualstudio.com/items?itemName=VisualStudioPlatformTeam.Double-ClickMaximize) - Allows you to easily maximize docked windows by double-clicking their title bar. Not necessary but quite convenient.

# Useful Links #
* [Doxygen Documentation](http://www.doxygen.nl/manual/index.html) - Our documentation generation tool. Look in the *Documenting the code* section if you need examples.
* [FMOD Documentation](https://fmod.com/resources/documentation-api?version=2.02&page=welcome.html) - Our audio library
* [Allegro Documentation](https://liballeg.org/stabledocs/en/allegro.html) - Our drawing library, as mentioned below we use a slightly customized version of it
* [Luabind Documentation](https://github.com/luabind/luabind/wiki/Docs) - Our current lua-binding solution
* [Sol3 Documentation](https://sol2.readthedocs.io/en/latest/index.html) - Our potential future lua-binding solution
* [Old CC Version Lua Data Objects](http://wiki.datarealms.com/LuaDocs/Index) - The old DRL wiki for CC lua objects; it won't be perfectly up-to-date but it can still be useful for its ease-of-access
* [Weegee's Script Toolbox](https://github.com/weegee720/Cortex-Command-Community-Project-Toolbox) - A repo with some useful CC related tools

# Useful Information
* *C++ Version:* C++17
* *Allegro Version:* 4.4.3.1 (custom build)
* *Lua Version:* 5.1.4 with MoonJIT 2.2.0

# Important Build Information and Limitations
* MacOS builds are not currently directly supported.
* All source and binary dependencies required to build the project are included.
* This version uses a slightly modified version of Allegro. The only difference from the original is a custom window borderless mode implemented to fix fullscreen issues. If you're gonna rebuild Allegro you'll probably need to disable custom calls in FrameMan.