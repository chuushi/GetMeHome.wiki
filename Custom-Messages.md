So, you want to use your own custom messages for your server?  Or do you want to add a new language?  **It's possible since GetMeHome v2.0.0!**

## Steps

1. Go to the GetMeHome plugin's data folder (`./plugins/GetMeHome/`)
2. Create a new directory and name it `i18n`.
3. Create a new file named `GetMeHome.properties`.
    * If you want to make the file for a specific locale, you can use underscores to add the language (and region) indicator. (If you want to create American English translation, use `GetMeHome_en_US.properties`)
4. Copy the contents of [this page](https://raw.githubusercontent.com/SimonOrJ/GetMeHome/master/src/main/resources/i18n/GetMeHome.properties) into the newly created file, and start editing!
5. For any messages you do not want to translate, simply delete those lines.  The plugin's default messages will be used for the missing translation keys.

## Non-ASCII text

Java's `.properties` file is [encoded in Latin-1](https://stackoverflow.com/questions/4659929/how-to-use-utf-8-in-resource-properties-with-resourcebundle).  Java cannot parse `.properties` file that contain non-Latin-1 text and will throw an exception if you try to use characters that are not encoded in Latin-1.  You will have to use the Unicode escape version of the text, or you can write the file then run it through [native2ascii](https://www.google.com/search?q=native2ascii).

For example, if you want to use "Español" for one of the text, you cannot just put
```properties
language.name=Español
```

You need to use
```properties
language.name=Espa\u00f1ol
```
where `\u00f1` indicates the Unicode for the character "ñ".  Similar translation must be done for all other accented characters, CJK-languages, etc.

*The `.properties` files listed [within this project](https://github.com/SimonOrJ/GetMeHome/tree/master/src/main/resources/i18n) are exempt.  A maven plugin "native2ascii" automatically translates the text into latin.* 

## Placeholder order

You will see `%s` being used throughout the file.  These are placeholders for name, home count, etc.  There are times when you want to reverse the order of the `%s` placeholders.  If this is the case, you can use the `%1$s` to indicate the first placeholder, `%2$s` for second placeholder, and on and on.

For example, you want to edit this message:
```properties
commands.listhomes.self=You have %s/%s homes: %s
```

The first `%s` indicates your current home count, second `%s` indicates your home limit, and the third `%s` indicates the list of homes.  The above is equal to the following:
```properties
commands.listhomes.self=You have %1$s/%2$s homes: %3$s
```

If you want to move the ordering around, you can do so freely!
```properties
commands.listhomes.self=Out of %2$s homes possible, you only have set %1$s homes. The homes are: %3$s
```
