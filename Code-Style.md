Here you can find code style rules we try to keep while writing code for this project.

### Code convention

We use _Prettier_ along with _ESlint_ to keep our code well formatted. We also have _precommit hooks_ that format code and do not allow to commit if code contains lint errors. Also:

* _Variables/Local constants_. They are written in camelCase starting with lowercase letter. E.g. `const someNiceConstant` and `let niceVariable`.
* _Global constants_. They are written with all UPPERCASE letters separated by underscore. E.g. `const SOME_GLOBAL_CONSTANT`.
* _Class names_. Are written starting with Uppercase letter in camelCase. E.g. `class SomeClassName`.
* _Function/method names_. They are written in camelCase starting with lowercase letter. E.g. `function getSmth()`.

### File and entity naming

* _Components_. File name should be the same as component name. It should start from Uppercase letter. E.g. `AppBar.js` for `class AppBar extends Component`.
* _Services_. File name should match service name. Service name should start with Uppercase letter. It should end up with `Service`. E.g. `FirebaseService.js` for `class FirebaseService`. Service methods should typically be static.
* _Reducers/Action creators_. The file name should match the entity name. The name of reducer should match entity name with `Reducer` at the end. E.g. `auth.js` for `function authReducer(...)`.

### Directory structure

```
package.json
webpack.config.json
...

src/
  store/
    actionCreators/
      entity1.js
      entity2.js
      ...

    reducers/
      entity1.js
      entity2.js
      ...

    actionTypes.js
    index.js

  services/
    FirebaseService.js
    OtherService.js
    ...

  components/
    page1/
      Page1.js
      ...
    page2/
      Page2.js
      ...
    shared/
      SomeSharedThing.js
      ...
    App.js

  config.sample.js
  index.js

```
