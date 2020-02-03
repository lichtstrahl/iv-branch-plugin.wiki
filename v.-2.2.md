## Подключение плагина
Подключение плагина осуществаляется в соответствии с [документацией](https://github.com/lichtstrahl/iv-branch-plugin/wiki/v.-2.1) к версии **2.1**  
## Обновляем версию
Ставим текущую версию плагина **2.2**  
```
<groupId>iv.plugin</groupId>
<artifactId>iv-branch-maven-plugin</artifactId>
<version>2.2</version>
```
## Изменение конфигурации
В связи с новым функционалом появилось два новых параметра в конфигурации:
* `<exportFilename>` Имя файла, который будет создан в корне проекта и после этапа **validate** хранить изменённую версию проекта
* `<rewriteFile>` (_true, false_) Флаг, показывающий следует ли перезаписывать содержимое, если файл с таким именем уже существует. По умолчанию false, т.е. экспорт не будет произведён.

### Пример конфигурации
Свойство с именем, указанным в `<versionPropertyName>` уже должно быть объявлено в **pom.xml**  
Более подробно описано [здесь](https://github.com/lichtstrahl/iv-branch-plugin/wiki/v.-2.1)
```
<configuration>
    <versionPropertyName>iv.v</versionPropertyName>
    <exportFilename>export</exportFilename>
    <rewriteFile>true</rewriteFile>
</configuration>
```

# Run/Debug configuration
Не забываем выполнить действия, описанные в последнем пункте [документации](https://github.com/lichtstrahl/iv-branch-plugin/wiki/v.-2.1) к версии **2.1**  
Пример результата после запуска [здесь](https://drive.google.com/file/d/1uSJgNLmWCF1NBb-DMr6QNdGturFBmNw2/view?usp=sharing)  
При возникновении проблем следует **пересоздать** конфигурацию запуска Run/Debug configuration в Intellij IDEA
 