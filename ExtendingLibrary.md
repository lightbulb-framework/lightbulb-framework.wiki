## Extend Library

In order to extend the existing library files, you have to either place the files at "lightbulb/data/" or at "~/.Lightbulb" in your home folder. In both cases, the files must be places in folders named "regex", "grammars", "trees" or "configs", depending on their type.

## Library Format

For each file that you want to create, there must be always another one, having the same name, with a ".py" extension, containing the metadata about the file. For example, lets say that we want to create the "sample.y" file, then the "sample.py" file must be also created, containing the following content:

```
META = {
        'author': 'Your name goes here',
        'description': 'A short description about the file',
        'type':'File Type (can be one of the Regex, Grammar, Tree, Configuration)',
        'comments': ['Comments go here']
}
```

Now about the format of the normal files, it depends on their type.
 * For regex, the file should comply with the FLEX type
 * For grammars, the format is as following:
 ```
 ```
 * For trees, the file is a binary tree in json format, as the following:
 ```
 ```
 * For configs, the file is a list of records in json format, as following:
 ```
 ```

