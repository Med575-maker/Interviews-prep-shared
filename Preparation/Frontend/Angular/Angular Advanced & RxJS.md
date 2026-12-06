---
type: study-note
tags: [angular, rxjs, ngrx, performance]
---
# ⚡ Angular Advanced, RxJS and Performance

## Observable vs Promise

| Observable | Promise |
|---|---|
| Stream of values | One eventual result |
| Can be lazy | Starts when created |
| Operators and unsubscribe | No general built-in cancellation |
| Can complete/error | Settles once |

HttpClient returns Observables. Unsubscribe can cancel in-flight HTTP work.

## Subject types
Subject: multicast without initial value. BehaviorSubject: initial value and latest value for new subscribers. ReplaySubject: replays configured previous values.

## RxJS operators

| Operator | Behavior |
|---|---|
| map / filter | transform / select |
| switchMap | cancel previous inner subscription; keep latest |
| mergeMap | concurrent inner work |
| concatMap | queue sequentially |
| exhaustMap | ignore new values while current work active |
| debounceTime | wait for quiet period |
| distinctUntilChanged | skip consecutive duplicates |
| catchError | handle stream error |

~~~mermaid
flowchart TD
 A[New event] --> B{Current work?}
 B -->|Keep latest| S[switchMap]
 B -->|Concurrent| M[mergeMap]
 B -->|Queue| C[concatMap]
 B -->|Ignore new| E[exhaustMap]
~~~

~~~ts
terms.pipe(
 debounceTime(300),
 distinctUntilChanged(),
 switchMap(q => this.http.get<User[]>('/api/users', { params: { q } }))
);
~~~

Prefer async pipe in templates. For imperative component subscriptions, modern Angular offers takeUntilDestroyed. HttpClient calls normally complete; subjects/events may be long-lived.

## Change detection and signals
OnPush can reduce checks by relying on explicit input changes, events, signals and marked views. Use immutable updates when relying on reference changes.

- markForCheck(): mark view for a future check.
- detectChanges(): run detection immediately for view/children.
- signal(): reactive value.
- computed(): derived value.
- effect(): side effect; avoid duplicating derived state.

~~~ts
count = signal(0);
doubleCount = computed(() => this.count() * 2);
increment() { this.count.update(v => v + 1); }
~~~

## NgRx
Actions describe events; reducers calculate next state; selectors read/derive state; effects handle side effects such as API calls.

~~~mermaid
flowchart LR
 UI[Component] --> A[Action]
 A --> R[Reducer]
 R --> S[Store]
 S --> SEL[Selector]
 SEL --> UI
 A --> E[Effect]
 E --> API[API]
 API --> A
~~~

A simple service with signals/RxJS may be enough for small state. Use NgRx when complex shared flows justify structure.

## HTTP, performance and security
Interceptors attach headers, normalize errors or log requests. Never log tokens. Retry only transient failures.

Optimize with lazy routes, OnPush/signals where useful, stable list tracking, pagination/virtual scroll, small bundles and profiling.

Angular sanitizes many template bindings, but unsafe HTML and bypassSecurityTrust can reintroduce XSS. Never trust user HTML. Backend must enforce permissions.

## Interview questions
switchMap vs mergeMap? Subject vs BehaviorSubject? What does OnPush change? async pipe benefit? detectChanges vs markForCheck? NgRx actions/reducers/selectors/effects? How prevent leaks? How optimize huge list?

## Quiz
1. Which operator queues? 2. Which ignores while busy? 3. Does sanitization make arbitrary HTML safe?

<details><summary>Answers</summary>
1. concatMap. 2. exhaustMap. 3. No.
</details>
