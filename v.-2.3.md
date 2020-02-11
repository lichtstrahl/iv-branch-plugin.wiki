# Обновляем версию плагина
```
<groupId>iv.plugin</groupId>
<artifactId>iv-branch-maven-plugin</artifactId>
<version>2.3</version>
```

# Изменение конфигурации
В связи с добавлением нового функционала, в конфигурации добавилось поле `<ignoreBranch>`. Поле не обязательное, по умолчанию оно пустое, т.е. нет игнорируемых веток. Чтобы указать ветки необходимо перечислить их имена через запятую.  
Например: `<ignoreBranch>master, dev, maven-plugin</ignoreBranch>` (символы пробела в данном случае не обязательны)  
Если имя текущей **git**-ветки находится в вышеуказанном списке, то изменение версии не будет происходить.
Пример конфигурации со всеми параметрами:  
```
<configuration>
    <versionPropertyName>iv.v</versionPropertyName>
    <exportFilename>export</exportFilename>
    <rewriteFile>true</rewriteFile>
    <ignoreBranch>master,iv,dev</ignoreBranch>
</configuration>
```

# Задача по экспорту
Поскольку задачи экспорта и подмены версии могут выполняться независимо, они были разделены на отдельные **maven**-цели 
`version` и `export` соответственно.  
**ВАЖНО** Теперь запуск цели `version` не производит записи в файл, только подмену свойства проекта.   

Теперь, чтобы имитировать старый функционал необходимо явно указать `export` в списке запускаемых целей.  
Пример фрагмента **pom.xml**  
```
<plugin>
...
                <executions>
                    <execution>
                        <goals>
                            <goal>version</goal>
                            <goal>export</goal>
                        </goals>
                        <phase>validate</phase>
                    </execution>
                </executions>
...
</plugin>
```
Обращаю внимание на порядок этих целей. Сначала подменяем версию, потом её экспортируем (очевидно)

# Пример использования плагина
```
<plugin>
                <groupId>iv.plugin</groupId>
                <artifactId>iv-branch-maven-plugin</artifactId>
                <version>2.3</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>version</goal>
                            <goal>export</goal>
                        </goals>
                        <phase>validate</phase>
                    </execution>
                </executions>
                <configuration>
                    <versionPropertyName>iv.v</versionPropertyName>
                    <exportFilename>export</exportFilename>
                    <rewriteFile>true</rewriteFile>
                    <ignoreBranch>master</ignoreBranch>
                </configuration>
            </plugin>
```
# Запуск проекта
Аналогично последнему пункту [документации](https://github.com/lichtstrahl/iv-branch-plugin/wiki/v.-2.2) к **v.2.2**  
Кратко: В Run/Debug конфигурации заменяем этап **build** на выполнение **maven:compile**