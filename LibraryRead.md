In order to access the library programmatically using the CLIFF API, it is first required to import cliff's CommandManager and App modules. 

```
from cliff.app import App
from cliff.commandmanager import CommandManager
```

Then, since we want to read the library and print the content of the files, import the LibraryModules and LibraryCat from lightbulb.cli.show

```
from lightbulb.cli.show import LibraryModules, LibraryCat
```

We also create a class (the name can be arbitrary), with the class variables "folder" (it is required by LibraryModules) and "component" (it is required by LibraryCat). We can now use this class to pass arguments to LibraryModules and LibraryCat

```
class parsed_args():
    folder = None
    component = None
```

Also, initiate a LightBulb app

```
class LightBulb(App):

    def __init__(self):
        super(LightBulb, self).__init__(
            description='LightBulb App',
            version='0.1',
            command_manager=CommandManager('cliff.lightbulb'),
            deferred_help=False,
            )
        self.library = LibraryModules(self,self,None)
        self.libraryCat = LibraryCat(self,self,None)
```

Finally, define the functions that will read the results

```
    def readlibrary(self, folder):
        try:
            target = parsed_args()
            target.folder = folder
            details = self.library.take_action(target)[1]
            if len(details) > 0:
                for x in details:
                    if x:
                        print x
                        if x[2] == 'Folder':
                            self.readlibrary(folder+"/"+x[0])
                        else:
                            if x[2] != 'FST':
                                print "Reading ",folder+"/"+x[0]
                                self.readlibraryfile(folder+"/"+x[0])
        except:
            pass
  
    def readlibraryfile(self, requestedfile):
        target = parsed_args()
        target.component = requestedfile
        details = self.libraryCat.take_action(target)[1]
        if len(details) > 0:
            print details
```

Now we can execute the app and read all the library files

```      
myapp = LightBulb()
myapp.readlibrary(".")

```