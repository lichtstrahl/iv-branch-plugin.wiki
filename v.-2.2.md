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
* `<rewriteFile>` (_true, false_) Флаг, показывающий следует ли перезаписывать содержимое, если файл с таким именем уже существует. По умолчанию false, т.е. повторный экспорт не будет произведён.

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
Если действия, описанные в последнем пункте [документации](https://github.com/lichtstrahl/iv-branch-plugin/wiki/v.-2.1) к версии **2.1** не сработали, то существует альтернативный способ отредактировать конфигурацию. Вместо команды build следует указать maven-команду **compile**, которая будет учитывать последовательность фаз, указанную нами в **pom.xml**  
Выглядеть это будет [так](https://drive.google.com/open?id=13_0Su3my6YkT98xkYJhIWP-9Vb6KO6ke)  
Пример результата после запуска [здесь](https://drive.google.com/file/d/1uSJgNLmWCF1NBb-DMr6QNdGturFBmNw2/view?usp=sharing)  
При возникновении проблем следует **пересоздать** конфигурацию запуска Run/Debug configuration в Intellij IDEA
 