These steps are built under the assumption that you are using [typescript](https://www.typescriptlang.org/) in your NodeJS project. easy-fm can function without typescript, though since you are interacting with a database it is highly recommended.

# 1. Specifying your database schema (typescript only)
When creating a new project with easy-fm, your first step should be to specify your database schema. This will help prevent issues later on if you specify and stick to the schema now.

A schema may look something like this:
```typescript
import {DatabaseStructure, Field, Portal, Container} from "@jd-data-limited/easy-fm"

interface SCHEMA extends DatabaseStructure {
    layouts: {
        "MyFirstLayout": { // Replace "MyFirstLayout" with the actual name of your layout in your FileMaker database
            fields: {
                "MyTextField": Field<string>,
                "MyNumberField": Field<number>,
                "MyDateField": Field<Date>,
                "MyTimeField": Field<Date>,
                "MyTimestampField": Field<Date>,
                "MyContainerField": Field<Container>,
                "MyCalculationField": Field<readonly number>,
                "MySummaryField": Field<readonly number>
            },
            portals: {
                "RelatedTable": Portal<{
                    "RelatedTable::RelatedField": Field<string>
                }>
            }
        }
    }
}
```

# 2. Connect to your database server
Once you've specified your database schema, you'll want to setup the connection to your database. Easy-FM requires you to create an object that represents the database host/server first, then connect.

```typescript
import {FMHost} from "@jd-data-limited/easy-fm"

const HOST = new FMHost(
    "https://localhost", // The address of your FileMaker server. This MUST begin with either http:// or https://
    0 // Your server's timezone offset in minutes
)
const DATABASE = HOST.database<SCHEMA>({
    database: "MyDatabase.fmp12",
    credentials: {
        method: "filemaker",
        username: "api_username",
        password: "api_password"
    },
    externalSources: []
})

DATABASE.login().then(() => {
    // Do stuff here...
})
```
> To account for different timezones, easy-fm requires that you pass the timezone of your database host into the FMHost() constructor.

# 3. Accessing a layout
Now that you're connected, the next thing you'll need to know is how to access a layout and it's data. Remember that your code cannot access any data until it has logged in (see above).

To get a layout, use this method:
```typescript
const layout = DATABASE.getLayout("MyFirstLayout")
```
> **NOTE:** Easy-FM is not a layout editor, and only has access to the fields on the layout. It cannot see how a layout looks.

## Accessing layout metadata
In most cases, you will not need to know how to access a layout's metadata. But it may help you get familiar with how Easy-FM works.
```typescript
let metadata = await layout.getLayoutMeta()
console.log(metadata)

// EXAMPLE OUTPUT:
// {
//   fieldMetaData: [
//     {
//       name: 'OneVeryLongField',
//       type: 'normal',
//       displayType: 'editText',
//       result: 'text',
//       global: false,
//       autoEnter: false,
//       fourDigitYear: false,
//       maxRepeat: 1,
//       maxCharacters: 0,
//       notEmpty: false,
//       numeric: false,
//       timeOfDay: false,
//       repetitionStart: 1,
//       repetitionEnd: 1
//     }
//  ],
//  portalMetaData: {
//    test: [ [Object], [Object], [Object], [Object], [Object], [Object] ]
//  }
}
```

## Running a script
Scripts can be run from a layout object like so:
```typescript
let result = await layout.runScript({name: "MyScript", parameter: "My script's parameter"})
console.log(result.scriptError, result.scriptResult)
```
