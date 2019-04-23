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
|- @shared/ #shared modules, containers, components, styles, utilities, pipes, directives, services, etc
|- app/
   |-- root/ # main module (it should have a similar structure)

   |-- feature/ # feature module
        |-- feature.module.ts
        |-- feature.routing.module.ts

        |-- store/
             |-- actions/
                   |-- feature-x.actions.ts
                   |-- index.ts
             |-- effects/
                   |-- feature-x.effects.ts
                   |-- index.ts
             |-- reducers/
                   |-- feature-x.reducer.ts
                   |-- index.ts
             |-- selectors/
                   |-- feature-x.selector.ts
                   |-- index.ts
             |-- state/
                   |-- feature-x.state.ts
                   |-- index.ts
             |-- index.ts

        |-- sandbox/ # abstraction layer for ngrx logic
             |-- feature.sandbox.ts

        |-- guards/  # optional route guards
             |-- guard-x.guard.ts
             |-- index.ts

        |-- services/  # optional services (just related to the present module)
             |-- service-x.service.ts
             |-- index.ts

        |-- containers/ # module main component container(s)
              |-- feature.component.ts

        |-- components/ # dumb component(s)
              |-- component-a/
                    |-- component-a.component.ts       
```

## Links:
- [Angular architecture patterns – Detailed project architecture](https://netmedia.io/dev/angular-architecture-patterns-detailed-project-architecture_5619)
- [Angular architecture patterns – Additional application features](https://netmedia.io/dev/angular-architecture-patterns-additional-application-features_5670)
