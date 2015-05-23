### Features

* Use ES6 and AMD to build a modular application.
* Flat and modular project structure for parallel development. 
* Adopts AngularJS Style Guides from [johnpapa](https://github.com/johnpapa/angularjs-styleguide/), [gocardless](https://github.com/gocardless/angularjs-style-guide)
* Modular SASS inspired by [SMACSS](http://smacss.com/), CSS Autoprefixing
* [Material Design](https://github.com/angular/material) UI Components (W.I.P)
* Watch source files (ES6, SASS) and build incrementally.
* Source Maps for CSS & JS
* Unit (karma) and e2e (protractor) tests works with your AMD/ES6 code.
* Cross Browser CSS & HTML Injection with BrowserSync [Action Sync, Code Sync]
* Build environment (DEV, TEST, CI, PROD) aware gulp tasks. 
* Incremental builds and auto-testing. [_gulp --env=TEST serve_]
* _Mocked Backend Workflow_ - help with mocking your backend and backend-less development.
* Produce optimized, production ready bundles for deployment. Can produce multiple bundles for lazy loading modules on demand.    
* Your choice of Reusable Components - Angular Directives, Native Web Components, ReactJS all in ES6.  
* Achieve some of the Angular 2.0 goals while still running on Angular 1.3.x
* TypeScript style assertions are enabled in development env for run-time type checking. 
* Animations for rich user experience. 

### Design Patterns 

* Authentication and Fine-grained Authorization - OAuth, [JSON Web Tokens](http://jwt.io/) 
* App-Wide Notifications: ability for any components consistently display error, warn, info messages to the user.
* App-wide Translations and Localization.
* _Functional Reactive Programming_: EventBus, EventStream and RxHTTP facades for Streaming REST API.
* 3-way data binding with [Differential Synchronization](https://neil.fraser.name/writing/sync/) and [JSON Patch](http://jsonpatch.com/) over STOMP
* Resiliency - Retry, Governor, Fallback, Circuit-breaker (W.I.P)
* Caching as a Cross-Cutting Concern.
* Hierarchical and Faceted Navigation.
* Pagination and composable queries to express data dependencies and avoid over/under fetching data from REST API.
* Use ES6 Proxies and ES6+ annotations for AOP.
