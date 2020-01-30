# application.yml
Объявляем "заменяемый" параметр.  
Например:  `plugin.iv.mavenVersion: @iv.v@`  
Символ `@` используется в качестве разделителя в maven-resources-plugin  

# Plugin-Repository
Добавляем в **pom.xml** данный репозиторий в качестве репозитория для поиска плагинов.  
```
    <pluginRepositories>
        <pluginRepository>
            <id>iv-branch-plugin-mvn-repo</id>
            <url>https://raw.github.com/lichtstrahl/iv-branch-plugin/mvn-repo/</url>
            <snapshots>
                <enabled>true</enabled>
                <updatePolicy>always</updatePolicy>
            </snapshots>

        </pluginRepository>
    </pluginRepositories>
```

# Объявление плагина
Объявляем плагин в разделе  `<build>`  
Указываем:  
1. Актуальную версию (2.1)
2. Запуск цели **version** на этапе **validate**
3. Название `<property>`, в которой будем подменять версию

```
          <plugin>
                <groupId>iv.plugin</groupId>
                <artifactId>iv-branch-maven-plugin</artifactId>
                <version>2.1</version>
                <executions>
                    <execution>
                        <goals><goal>version</goal></goals>
                        <phase>validate</phase>
                    </execution>
                </executions>
                <configuration>
                    <versionPropertyName>iv.v</versionPropertyName>
                </configuration>
            </plugin>
```

# Объявляем свойства
Указываем свойство с нужным именем в разделе `<property>`
```
<properties>
  <iv.v>0.0.0</iv.v>
</properties>
```

# Конфигурация maven-resources-plugin
Данный плагин отвечает за "отображение" свойств, указанных в **pom.xml** в одно из **application.yml**  
Выбираем разделитель по умолчанию `@`
```
<execution>
  <id>default-resources</id>
  <configuration>
    <useDefaultDelimiters>true</useDefaultDelimiters>
  </configuration>
</execution>
```

Наконец самое важное, данный запуск `default-resources` осуществляется в фазе validate и копирует всю папку с ресурсами, что мешает нам подменить свойства в **application.yml**  
Задаём этап запуска **compile**
```
<id>default-resources</id>
<phase>compile</phase>
```


# Клиентская часть
На этом этап подготовки закончен. Теперь мы можем обратиться к изменённому maven-property из Java-кода.  
Объявляем поле 
```
@Value("${plugin.iv.mavenVersion}")
private String mavenVersion;
```
Результат: `Exit: ...PluginController.getProperty() with result = <200 OK,0.0.0-maven-plugin,{}>`  
К версии, указанной в maven-property добавилось имя текущей ветки в git-репозитории.