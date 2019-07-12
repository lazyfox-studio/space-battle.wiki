Зависимости, используемые в проекте, можно скачать одним архивом [здесь](https://yadi.sk/d/E5wB-m-TsBcUCw) (конфигурация для Windows 64-bit VC++ 15 2017/2019).<br>
Для того чтобы выполнялась сборка проекта, в настройках (платформа x64) должны быть добавлены следующие значения:

* **C/C++ - Общие - Дополнительные каталоги включаемых файлов:** <br>
`<path-to-LFDependencies>/SFML-2.5.1-x64/include;<path-to-LFDependencies>/Lua-5.3.5-x64/include;`
* **Компоновщик - Общие - Дополнительные каталоги библиотек:**<br>
`<path-to-LFDependencies>/SFML-2.5.1-x64/lib;<dependencies>/Lua-5.3.5-x64;`

<br>
В конфигурации проекта уже заданы следующие настройки:

* **Дополнительные определения компоновщика:** <br>
`SFML_STATIC;`
* **Дополнительные зависимости компоновщика:**
    * Debug: <br>
`lua53.lib;opengl32.lib;freetype.lib;winmm.lib;gdi32.lib;sfml-system-s-d.lib;sfml-window-s-d.lib;sfml-graphics-s-d.lib;openal32.lib;flac.lib;vorbisenc.lib;vorbisfile.lib;vorbis.lib;ogg.lib;sfml-audio-s-d.lib;`
    * Release: <br>
`lua53.lib;opengl32.lib;freetype.lib;winmm.lib;gdi32.lib;sfml-system-s.lib;sfml-window-s.lib;sfml-graphics-s.lib;openal32.lib;flac.lib;vorbisenc.lib;vorbisfile.lib;vorbis.lib;ogg.lib;sfml-audio-s.lib;`

<br>
<i>Примечание.</i> Если IntelliSense не обнаруживает файлы SFML и Lua, то пути к каталогам дополнительно можно указать в параметре <b>Каталоги VC++ - Каталоги исходного кода</b>.