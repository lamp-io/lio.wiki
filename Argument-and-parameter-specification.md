General structure:
```
Available commands:
 modelName
  modelName:delete <id>    DELETE                  // <id> is a required argument
  modelName:describe <id>  GET                     // <id> is a required argument
  modelName:list           GET
  modelName:new            POST
  modelName:update <id>    PATCH                   // <id> is a required argument
```

Example:
```
Available commands:
 app_backups
  app_backups:delete <id>    Delete an app_backup // <id> is a required argument
  app_backups:describe <id>  Gets app_backup      // <id> is a required argument
  app_backups:list           List app_backups
  app_backups:new            Back up an app
  //app_backups:update       // app_backups do not have an update
 apps
  apps:delete <id>    Delete an app               // <id> is a required argument
  apps:describe <id>  Gets your app description   // <id> is a required argument
  apps:list           List apps
  apps:new            Creates a new app
  apps:update <id>    Updates an app              // <id> is a required argument
 files
  files:delete <id>   Delete file                 // <id> is a required argument
  files:download <id> Download files              // <id> is a required argument
  files:list          List files
  files:update <id>   Update file                 // <id> is a required argument
  files:new           Uploads file
```

Subcommands:
```
 files
  files:update <id>   Update file                 // <id> is a required argument

files:update has default behavior and three sub-commands. Ideally,
they look like this:

$ lio files:update <id>                          // <id> is a required argument
$ lio files:update:fetch <id>                    // <id> is a required argument
$ lio files:update:move <id>                     // <id> is a required argument
$ lio files:update:unarchive <id>                // <id> is a required argument
```
