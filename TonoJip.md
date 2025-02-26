TonoJip is a lightweight Java INI-parsing library, that can be used for writing and reading INI files. Because INI is not standardised, this parser knows multiple standards.

## Download

Maven:

```xml
<dependency>
    <groupId>io.github.Gregor-Gottschewski</groupId>
    <artifactId>tonojip</artifactId>
    <version>1.0.0</version>
</dependency>
```

You can download TonoJip Jar directly from [GitHub Packages](https://github.com/Gregor-Gottschewski/tonojip/packages/) if you prefer.

## License

This project is under MIT license. Read the license before copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software.

```
Copyright (c) 2025 Gregor Gottschewski

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal in the
Software without restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## INI overview

An INI-file consists of two main elements: sections and key-value-pairs, that are ordered like that:

```ini
# Some useless comment
[developer]
species=Human
food=Pizza
environment=vim
```

TonoJip represents these and more elements with `Section`, `Key`, `Value` and `KeyValuePairMap`.
By that, you can rebuild the INI-file shown before very simply:

```java
Section developerSection = new Section("Some useless comment");
developerSection.getPairMap().put(new Key("species"), new Value("Human"));
developerSection.getPairMap().put(new Key("food"), new Value("Pizza"));
developerSection.getPairMap().put(new Key("environment"), new Value("vim"));
```

## Writing files

Use the `IniFileWriter` to write INI-files. To write the INI-file shown above, an `IniFile` object has to be created:

```java
IniFile iniFile = new IniFile();
iniFile.getSections().put("developer", developerSection);
```

Afterwards, we're ready to write the data to a file:

```java
try (OutputStream os = new FileOutputStream("path/to/test-file.ini")) {
    IniFileWriter writer = new IniFileWriter(new OutputStreamWriter(os));
    writer.write(iniFile);
}
```

## Reading files

Files can be read by using the `IniFileReader`:

```java
try (InputStream inifile = new FileInputStream("path/to/test-file.ini")) {
    IniFileReader reader = new IniFileReader(new InputStreamReader(inifile));
    String environment = reader.parse().getSections().get("developer").getPairMap().get("environment");
    System.out.println(environment); // prints 'vim' to the console
}
```