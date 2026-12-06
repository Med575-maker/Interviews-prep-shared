---
type: study-note
tags: [angular, interview, frontend]
---
# 🎯 Angular Interview Question Bank

## Basics and architecture
- Angular vs AngularJS?
- Explain application architecture.
- Component vs directive?
- NgModule vs standalone component?
- @Component vs @NgModule?
- Interpolation, property, event and two-way binding?
- Structural vs attribute directive?
- Pipes and custom pipes?
- Lifecycle hooks and order?

## Components and templates
- Inline vs external template?
- Parent-child communication?
- Input vs Output?
- ng-content?
- ViewChild vs ContentChild?
- ngOnInit vs ngOnChanges?
- ngAfterViewInit vs ngAfterContentInit?

## Dependency injection and routing
- What is a service?
- Explain hierarchical DI.
- providedIn root vs component provider?
- useClass/useExisting/useFactory/useValue?
- How does Router work?
- Lazy loading?
- Guards and resolvers?
- Route params vs query params?
- routerLink vs href?
- Why are guards not backend authorization?

## Forms and RxJS
- Template-driven vs reactive?
- FormControl/FormGroup/FormArray?
- Custom validators?
- setValue vs patchValue?
- Observable vs Promise?
- Subject/BehaviorSubject/ReplaySubject?
- map/switchMap/mergeMap/concatMap/exhaustMap?
- HttpClient and interceptors?
- Error handling and retry?
- Prevent subscription leaks?

## Advanced, testing and security
- Change detection? Default vs OnPush?
- Signals and computed?
- detectChanges vs markForCheck?
- AOT vs JIT?
- SSR and hydration?
- Optimize bundle and large lists?
- NgRx actions/reducers/selectors/effects?
- XSS and Angular sanitization?
- async pipe vs manual subscribe?
- Test components/services/HTTP?
- Unit vs integration vs E2E?

## Scenario practice
**Search sends too many requests:** debounceTime + distinctUntilChanged + switchMap; backend pagination and limits.

**Huge table is slow:** profile DOM size, change detection, stable tracking, pagination/virtual scroll and payload.

**Two distant components share state:** service with signals/RxJS for simple state; NgRx for complex flows.

**Admin route hidden but API public:** add server-side authentication and authorization.

## Mini-project
Build user feature with paginated list, debounced search, detail route, reactive form, validation, HTTP interceptor and unit tests.
