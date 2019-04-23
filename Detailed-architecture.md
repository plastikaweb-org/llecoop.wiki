# Module structure:

The organization in modules will take into account the description of functionalities in each case. Thus we can have two main types of modules,
according to presentational or shared functionalities.

* Presentational functionalities (feature / presentational modules): logical units that represent isolated and reusable code, normally
* responsible for a specific task.
* Shared functionalities: shared logic throughout the application, used in several modules.
* Other functionalities (utility shared modules): another type of modules, which can be shared and have an internal logic and its own status
* control.
* The Featured Modules must be organized in directories with reasonable and descriptive names.
* The structure in directories should be as flat as possible.

More information on conventions in terms of names and structuring of projects in [Angular Style Guide](https://angular.io/guide/styleguide)

## Directory general structure

```bash
@fuse/ #fuse template shared modules, components, utilities, pipes,
directives, styles
@ice/ #new shared modules, containers, components, styles, utilities,
pipes, directives, services, etc
app/
# the main module
|-- root/
# the authentication module
|-- auth/
# the section module contains main components
|-- section/
|----guards/
|----section-wrapper/
|------section-detail/
|--------section-detail-tab/
|------section-home/
# Every main component defines:
<component>-routing.module.ts
<component>.component.html
<component>.component.ts
<component>.component.spec.ts
<component>.component.module.ts
# And section, section-detail, section-home defines:
<component>.sandbox.ts
```

