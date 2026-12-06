---
type: study-note
tags: [angular, frontend, typescript]
---
# 🅰️ Angular Fundamentals

## Architecture
Angular is a TypeScript framework. Modern Angular supports standalone components; older apps commonly use NgModules. AngularJS 1.x is a different older framework.

~~~mermaid
flowchart TB
 App[Application] --> Router[Router]
 App --> Root[Root component]
 Root --> Feature[Feature components]
 Feature --> Services[Services / DI]
 Services --> API[HttpClient / API]
~~~

## Components and directives
A component is a directive with a template. Directives add behavior or alter view structure. Structural directives create/remove views; attribute directives change behavior/appearance.

~~~ts
@Component({
 selector: 'app-user',
 template: '<h2>{{ user.name }}</h2>'
})
export class UserComponent {
 user = { name: 'Sara' };
}
~~~

## Data binding

| Type | Syntax | Direction |
|---|---|---|
| Interpolation | {{ name }} | class → view |
| Property | [disabled]="loading" | class → DOM |
| Event | (click)="save()" | event → class |
| Two-way | [(ngModel)]="name" | both |

## Lifecycle
constructor creates class/injects dependencies. ngOnInit runs after initial inputs are set. ngOnChanges responds to input changes. ngAfterViewInit runs after view children initialize. ngOnDestroy is for cleanup.

Common sequence: constructor → ngOnChanges → ngOnInit → content hooks → view hooks → checked hooks → ngOnDestroy.

## Templates and pipes
Know @if/@for and legacy *ngIf/*ngFor, ngClass, ngStyle, ng-content and pipes such as date, currency and async. Keep expensive business logic out of templates.

## Services and DI
@Injectable({providedIn:'root'}) normally provides app-level singleton. Component providers create scoped instances. Providers support useClass, useValue, useFactory and useExisting.

~~~ts
@Injectable({ providedIn: 'root' })
export class UserService {
 constructor(private http: HttpClient) {}
 getUsers() { return this.http.get<User[]>('/api/users'); }
}
~~~

## Component communication
Parent → child: input. Child → parent: output event. Shared state: service/store. ng-content projects content. ViewChild accesses view children; ContentChild accesses projected content.

## Routing
Router maps URLs to views. Route params identify resources; query params carry optional filters. RouterLink uses Angular navigation; href performs browser navigation. Guards control navigation but do not secure backend APIs.

~~~ts
export const routes: Routes = [
 { path: 'users/:id', component: UserDetailComponent },
 { path: '', redirectTo: 'users', pathMatch: 'full' },
 { path: '**', component: NotFoundComponent }
];
~~~

Lazy loading defers feature code until needed.

## Forms
Template-driven forms are simpler and template-centered. Reactive forms model controls in TypeScript and suit complex/dynamic forms.

~~~ts
form = new FormGroup({
 email: new FormControl('', [Validators.required, Validators.email]),
 age: new FormControl<number | null>(null, Validators.min(18))
});
~~~

Know FormControl, FormGroup, FormArray, custom validators, setValue and patchValue.

## Interview questions
- Component vs directive?
- @Component vs @NgModule?
- ngOnInit vs constructor?
- Input vs Output?
- ViewChild vs ContentChild?
- Reactive vs template-driven forms?
- RouterLink vs href?
- Why are guards not backend security?

## Quiz
1. How does child notify parent? 2. What runs after initial inputs? 3. Are guards sufficient for API security?

<details><summary>Answers</summary>
1. Output event. 2. ngOnInit. 3. No, authorize on server.
</details>
