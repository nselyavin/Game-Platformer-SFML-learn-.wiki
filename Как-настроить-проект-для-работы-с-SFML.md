В настройках проекта указать путь для включаемых заголовков и библиотек
Edit -> Project Property -> C/C++ -> General -> Additional Including Directories:
Прописать путь к папке includes, где установлен SFML
![Как должно быть](https://sun9-40.userapi.com/c857720/v857720449/8bd59/UgTbTqAEsQU.jpg)

Почти аналогично в Linker -> General -> Additional Library Derictories, только ссылка на папку lib:
![Вот так в линкере](https://sun9-31.userapi.com/c857720/v857720449/8bd6b/RJBMtyM2ujo.jpg)


Затем нужно файлы зависимости. Для этого нужно в Linker -> Input -> Additional Deppendencies, прописать их названия:
`sfml-graphics-d.lib;sfml-window-d.lib;sfml-audio-d.lib;sfml-system-d.lib;`
Ключ -d если используете debug версию компилятора. 

Также для этой версии компилятора нужно перенести файлы зависимости в папку debug вашего проекта:
![Как должно получиться](https://sun9-69.userapi.com/c857720/v857720449/8bd92/5QK3WGpw9wA.jpg)




