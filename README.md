# 500 Angular Interview Questions (Angular 21)

> **Version:** Angular 21.x | **Range:** Basic → Advanced  
> **Includes:** Code snippets, answers, and Angular 21-specific topics (zoneless, signals, Vitest, Signal Forms, Angular Aria, MCP)

---

## Table of Contents

1. [Angular Basics (Q1–Q50)](#1-angular-basics-q1q50)
2. [Components & Templates (Q51–Q100)](#2-components--templates-q51q100)
3. [Directives & Pipes (Q101–Q130)](#3-directives--pipes-q101q130)
4. [Services & Dependency Injection (Q131–Q160)](#4-services--dependency-injection-q131q160)
5. [Routing & Navigation (Q161–Q190)](#5-routing--navigation-q161q190)
6. [Forms (Q191–Q230)](#6-forms-q191q230)
7. [HTTP, RxJS & State (Q231–Q270)](#7-http-rxjs--state-q231q270)
8. [Signals & Reactivity (Q271–Q310)](#8-signals--reactivity-q271q310)
9. [Change Detection & Performance (Q311–Q340)](#9-change-detection--performance-q311q340)
10. [Testing with Vitest (Q341–Q370)](#10-testing-with-vitest-q341q370)
11. [SSR, Hydration & Build (Q371–Q400)](#11-ssr-hydration--build-q371q400)
12. [Security & Best Practices (Q401–Q430)](#12-security--best-practices-q401q430)
13. [Angular 21 Features (Q431–Q470)](#13-angular-21-features-q431q470)
14. [Architecture & Advanced Patterns (Q471–Q500)](#14-architecture--advanced-patterns-q471q500)

---

## 1. Angular Basics (Q1–Q50)

### Q1. What is Angular?

**Answer:** Angular is a TypeScript-based framework for building scalable single-page applications (SPAs) and server-rendered apps. Angular 21 is signals-first and zoneless by default for new projects.

```bash
ng new my-app
cd my-app
ng serve
```

---

### Q2. What is the difference between AngularJS (1.x) and Angular (2+)?

**Answer:** AngularJS uses controllers and `$scope`; modern Angular uses components, TypeScript, and a modular architecture. Angular 21 has no NgModules requirement — standalone components are the default.

```typescript
// AngularJS (1.x) — legacy
app.controller('HelloCtrl', function ($scope) {
  $scope.message = 'Hello';
});

// Angular 21
@Component({
  selector: 'app-hello',
  template: `<p>{{ message() }}</p>`,
})
export class HelloComponent {
  message = signal('Hello');
}
```

---

### Q3. What is a component in Angular?

**Answer:** A component controls a view (template + styles) and encapsulates UI logic. In Angular 21, components are standalone by default.

```typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-user-card',
  template: `
    <div class="card">
      <h2>{{ user().name }}</h2>
      <p>{{ user().email }}</p>
    </div>
  `,
  styles: [`.card { padding: 1rem; border: 1px solid #ccc; }`],
})
export class UserCardComponent {
  user = signal({ name: 'Alice', email: 'alice@example.com' });
}
```

---

### Q4. What is a module (NgModule) and is it still required in Angular 21?

**Answer:** NgModules group declarations, imports, and providers. They are **optional** in Angular 21 — standalone bootstrapping is preferred.

```typescript
// Legacy NgModule approach (still supported)
@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule],
  bootstrap: [AppComponent],
})
export class AppModule {}

// Angular 21 preferred approach
bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes)],
});
```

---

### Q5. What is `bootstrapApplication`?

**Answer:** It bootstraps a standalone Angular app without `AppModule`.

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { provideRouter } from '@angular/router';
import { AppComponent } from './app/app.component';
import { routes } from './app/app.routes';

bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes)],
});
```

---

### Q6. What is the Angular CLI?

**Answer:** The CLI scaffolds, builds, tests, and serves Angular apps. Angular 21 CLI defaults to Vitest and zoneless apps.

```bash
ng version
ng generate component users/user-list
ng build
ng test
```

---

### Q7. What file extensions are used in Angular projects?

**Answer:** `.ts` (logic), `.html` (templates), `.css`/`.scss` (styles), `.spec.ts` (tests).

```text
src/app/
  app.component.ts
  app.component.html
  app.component.scss
  app.component.spec.ts
```

---

### Q8. What is TypeScript and why does Angular use it?

**Answer:** TypeScript adds static typing, decorators, and modern JS features. Angular relies on decorators like `@Component`.

```typescript
interface User {
  id: number;
  name: string;
}

function getUserName(user: User): string {
  return user.name.toUpperCase();
}
```

---

### Q9. What is a decorator in Angular?

**Answer:** Decorators attach metadata to classes, properties, or methods.

```typescript
@Component({ selector: 'app-root', template: '<router-outlet />' })
export class AppComponent {}

@Injectable({ providedIn: 'root' })
export class AuthService {}
```

---

### Q10. What is the purpose of `angular.json`?

**Answer:** It configures build, serve, test, and lint targets for the workspace.

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": { "builder": "@angular/build:application" },
        "test": { "builder": "@angular/build:unit-test" }
      }
    }
  }
}
```

---

### Q11. What is the `src/main.ts` file?

**Answer:** The application entry point that calls `bootstrapApplication`.

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';

bootstrapApplication(AppComponent, {
  providers: [],
});
```

---

### Q12. What is an Angular workspace?

**Answer:** A monorepo or single-project folder managed by the CLI, containing apps and optional libraries.

```bash
ng generate library shared-ui
```

---

### Q13. What is a selector in a component?

**Answer:** The CSS selector used to render a component in templates.

```typescript
@Component({ selector: 'app-header', template: '<header>My App</header>' })
export class HeaderComponent {}
```

```html
<app-header></app-header>
```

---

### Q14. What is data binding?

**Answer:** Synchronizing data between component class and template.

```html
<!-- Interpolation -->
<p>{{ title() }}</p>

<!-- Property binding -->
<img [src]="imageUrl()" [alt]="title()" />

<!-- Event binding -->
<button (click)="save()">Save</button>

<!-- Two-way binding (forms) -->
<input [(ngModel)]="name" />
```

---

### Q15. What is interpolation?

**Answer:** `{{ }}` displays component data in the template.

```typescript
title = signal('Angular 21 Interview Prep');
```

```html
<h1>{{ title() }}</h1>
```

---

### Q16. What is property binding?

**Answer:** Sets DOM/component properties using `[property]="expression"`.

```html
<button [disabled]="isLoading()">Submit</button>
<app-chart [data]="chartData()" />
```

---

### Q17. What is event binding?

**Answer:** Listens to DOM events using `(event)="handler()"`.

```html
<input (input)="onSearch($event)" />
<button (click)="submit()">Go</button>
```

```typescript
onSearch(event: Event) {
  const value = (event.target as HTMLInputElement).value;
  this.query.set(value);
}
```

---

### Q18. What is two-way binding?

**Answer:** Combines property + event binding. Common with `ngModel` or signal forms.

```html
<input [(ngModel)]="username" name="username" />
```

```typescript
username = '';
```

---

### Q19. What is the difference between `{{ }}` and `[ ]` binding?

**Answer:** Interpolation sets text content; property binding sets element/component properties.

```html
<p>{{ user().name }}</p>        <!-- text -->
<img [src]="user().avatar" />   <!-- attribute/property -->
```

---

### Q20. What is a template in Angular?

**Answer:** The HTML view defined inline or via `templateUrl`.

```typescript
@Component({
  template: `<h1>Inline Template</h1>`,
})
export class InlineComponent {}

@Component({
  templateUrl: './external.component.html',
})
export class ExternalComponent {}
```

---

### Q21. What is `templateUrl` vs `template`?

**Answer:** `templateUrl` points to an external HTML file; `template` is inline. Use `templateUrl` for larger templates.

---

### Q22. What are `styleUrl` and `styles`?

**Answer:** Component-scoped styles, inline or external.

```typescript
@Component({
  styles: [`:host { display: block; }`],
  styleUrl: './card.component.scss',
})
export class CardComponent {}
```

---

### Q23. What is View Encapsulation?

**Answer:** Controls how component styles are scoped.

```typescript
@Component({
  encapsulation: ViewEncapsulation.Emulated, // default
  styles: [`h1 { color: navy; }`],
})
export class TitleComponent {}
```

Options: `Emulated` (default), `ShadowDom`, `None`.

---

### Q24. What is the `@Component` metadata object?

**Answer:** Configuration for selector, template, styles, imports, change detection, and more.

```typescript
@Component({
  selector: 'app-badge',
  standalone: true,
  imports: [CommonModule],
  template: `<span class="badge">{{ label() }}</span>`,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class BadgeComponent {
  label = input.required<string>();
}
```

---

### Q25. What is a standalone component?

**Answer:** A component that declares its own `imports` instead of relying on an NgModule.

```typescript
@Component({
  standalone: true,
  imports: [RouterLink, DatePipe],
  template: `<a routerLink="/home">{{ today | date }}</a>`,
})
export class NavComponent {
  today = new Date();
}
```

---

### Q26. What is `imports` in a standalone component?

**Answer:** Lists components, directives, and pipes used in the template.

```typescript
@Component({
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, UserCardComponent],
  template: `<app-user-card [user]="currentUser()" />`,
})
export class DashboardComponent {
  currentUser = signal({ name: 'Bob' });
}
```

---

### Q27. What is the Angular compilation process (AOT vs JIT)?

**Answer:** AOT compiles at build time (production default); JIT compiles at runtime (dev). Angular 21 builds are AOT-first via the unified application builder.

```bash
ng build              # AOT production build
ng serve              # dev server with fast rebuild
```

---

### Q28. What is Ivy?

**Answer:** Angular's rendering engine (default since v9+). It enables tree-shaking, smaller bundles, and faster compilation.

---

### Q29. What is `platformBrowserDynamic` vs `bootstrapApplication`?

**Answer:** `platformBrowserDynamic().bootstrapModule()` is the legacy module bootstrap. `bootstrapApplication()` is the modern standalone entry.

```typescript
// Legacy
platformBrowserDynamic().bootstrapModule(AppModule);

// Angular 21
bootstrapApplication(AppComponent, { providers: [] });
```

---

### Q30. What is `provideBrowserGlobalErrorListeners`?

**Answer:** An Angular 21 provider that registers global error listeners for unhandled errors in the browser.

```typescript
bootstrapApplication(AppComponent, {
  providers: [provideBrowserGlobalErrorListeners()],
});
```

---

### Q31. What is an Angular library?

**Answer:** Reusable code published as a package (e.g., `@my-org/ui`).

```bash
ng generate library ui-kit
```

---

### Q32. What is `tsconfig.json` used for?

**Answer:** TypeScript compiler options for the project.

```json
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2022",
    "experimentalDecorators": true
  }
}
```

---

### Q33. What Node.js version does Angular 21 require?

**Answer:** Node.js **v22.12+** or **v24.0+**.

```bash
node -v   # v22.12.0 or v24.13.1+
```

---

### Q34. What TypeScript version does Angular 21 require?

**Answer:** TypeScript **5.9+**.

---

### Q35. What is `package.json` role in Angular?

**Answer:** Declares dependencies (`@angular/core`, `@angular/router`, etc.) and npm scripts.

```json
{
  "dependencies": {
    "@angular/core": "^21.0.0",
    "@angular/router": "^21.0.0"
  }
}
```

---

### Q36. What is `zone.js` in Angular?

**Answer:** A library that patches async APIs to trigger change detection. **Optional in Angular 21** — new apps are zoneless by default.

```typescript
// Opt into Zone.js for legacy apps
import 'zone.js';
bootstrapApplication(AppComponent, {
  providers: [provideZoneChangeDetection()],
});
```

---

### Q37. What is zoneless change detection?

**Answer:** Change detection triggered by signals, events, and explicit marking — without Zone.js.

```typescript
@Component({
  template: `<p>{{ count() }}</p><button (click)="increment()">+</button>`,
})
export class CounterComponent {
  count = signal(0);
  increment() { this.count.update(v => v + 1); }
}
```

---

### Q38. What is `ChangeDetectionStrategy`?

**Answer:** Controls how often Angular checks a component for changes.

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `{{ data() }}`,
})
export class OnPushComponent {
  data = signal('fresh');
}
```

---

### Q39. What is the difference between Angular elements and components?

**Answer:** Angular Elements wraps components as Custom Elements (`<my-widget>`) for use outside Angular apps.

```typescript
const el = createCustomElement(MyWidgetComponent, { injector });
customElements.define('my-widget', el);
```

---

### Q40. What is `ApplicationConfig`?

**Answer:** The configuration object passed to `bootstrapApplication`, holding `providers`.

```typescript
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

---

### Q41. What is `inject()`?

**Answer:** A function to inject dependencies inside constructors, field initializers, or functions.

```typescript
export class UserService {
  private http = inject(HttpClient);
  private config = inject(APP_CONFIG);
}
```

---

### Q42. What is an environment file?

**Answer:** Stores per-environment configuration (API URLs, feature flags).

```typescript
// environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
};
```

```typescript
providers: [
  { provide: APP_CONFIG, useValue: environment },
]
```

---

### Q43. What is lazy loading?

**Answer:** Loading feature modules/routes on demand to reduce initial bundle size.

```typescript
export const routes: Routes = [
  {
    path: 'admin',
    loadComponent: () => import('./admin/admin.component').then(m => m.AdminComponent),
  },
];
```

---

### Q44. What is tree-shaking?

**Answer:** Build-time removal of unused code. Standalone imports improve tree-shaking in Angular 21.

---

### Q45. What is the difference between SPA and MPA?

**Answer:** SPA loads once and routes client-side; MPA reloads full pages per navigation. Angular supports both SPA and SSR/hybrid.

---

### Q46. What is `platformServer`?

**Answer:** Used for server-side rendering bootstrap on Node.js.

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app.component';
import { config } from './app.config.server';

const bootstrap = () => bootstrapApplication(AppComponent, config);
export default bootstrap;
```

---

### Q47. What is Angular's release schedule?

**Answer:** Major releases roughly every 6 months. Angular 21 was released November 2025.

---

### Q48. What is `ng update`?

**Answer:** Migrates Angular and dependencies to newer versions with schematics.

```bash
ng update @angular/core@21 @angular/cli@21
```

---

### Q49. What is a schematic?

**Answer:** A CLI script that automates code transformations (e.g., migrate to standalone, Karma → Vitest).

```bash
ng generate @angular/core:standalone
ng generate @angular/core:karma-to-vitest
```

---

### Q50. What is the Angular style guide?

**Answer:** Official conventions for naming, structure, and patterns. Key rules: one component per file, kebab-case files, `providedIn: 'root'` for singleton services.

```text
user-profile.component.ts   ✅
UserProfileComponent class  ✅
userProfile.component.ts    ❌
```

---

## 2. Components & Templates (Q51–Q100)

### Q51. What is `@Input()`?

**Answer:** Passes data from parent to child component. In Angular 21, prefer the `input()` function.

```typescript
// Modern (Angular 21)
@Component({ selector: 'app-child', template: `<p>{{ title() }}</p>` })
export class ChildComponent {
  title = input.required<string>();
  count = input(0); // optional with default
}

// Parent
<app-child [title]="'Hello'" [count]="5" />
```

---

### Q52. What is `@Output()`?

**Answer:** Emits events from child to parent. Prefer `output()` in Angular 21.

```typescript
@Component({ selector: 'app-child', template: `<button (click)="notify()">Click</button>` })
export class ChildComponent {
  clicked = output<string>();

  notify() {
    this.clicked.emit('child-clicked');
  }
}

// Parent
<app-child (clicked)="onChildClick($event)" />
```

---

### Q53. What is `input()` signal input?

**Answer:** A signal-based input API with better type safety and change tracking.

```typescript
export class ProductCardComponent {
  product = input.required<Product>();
  showPrice = input(true);

  displayPrice = computed(() =>
    this.showPrice() ? `$${this.product().price}` : ''
  );
}
```

---

### Q54. What is `output()`?

**Answer:** Creates an `OutputEmitterRef` for typed event emission.

```typescript
export class SearchBoxComponent {
  search = output<string>();

  onInput(value: string) {
    this.search.emit(value);
  }
}
```

---

### Q55. What is `model()` for two-way binding?

**Answer:** Creates a writable signal input/output pair for two-way binding.

```typescript
@Component({
  selector: 'app-counter',
  template: `
    <button (click)="count.set(count() - 1)">-</button>
    <span>{{ count() }}</span>
    <button (click)="count.set(count() + 1)">+</button>
  `,
})
export class CounterComponent {
  count = model(0);
}

// Parent — two-way binding
<app-counter [(count)]="total" />
```

---

### Q56. What is content projection (`ng-content`)?

**Answer:** Projects parent content into a child component slot.

```typescript
@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <header><ng-content select="[card-header]" /></header>
      <main><ng-content /></main>
      <footer><ng-content select="[card-footer]" /></footer>
    </div>
  `,
})
export class CardComponent {}
```

```html
<app-card>
  <h2 card-header>Title</h2>
  <p>Body content</p>
  <button card-footer>Action</button>
</app-card>
```

---

### Q57. What is `@if` control flow?

**Answer:** Replaces `*ngIf` with built-in template syntax (Angular 17+).

```html
@if (user()) {
  <p>Welcome, {{ user()!.name }}</p>
} @else if (loading()) {
  <p>Loading...</p>
} @else {
  <p>Please log in</p>
}
```

---

### Q58. What is `@for` control flow?

**Answer:** Replaces `*ngFor` with better performance and required `track`.

```html
<ul>
  @for (item of items(); track item.id) {
    <li>{{ item.name }}</li>
  } @empty {
    <li>No items found</li>
  }
</ul>
```

---

### Q59. What is `@switch` control flow?

**Answer:** Replaces `*ngSwitch` / `ngSwitchCase`.

```html
@switch (status()) {
  @case ('active') { <span class="green">Active</span> }
  @case ('inactive') { <span class="gray">Inactive</span> }
  @default { <span>Unknown</span> }
}
```

---

### Q60. What is `@let`?

**Answer:** Declares local template variables.

```html
@let user = currentUser();
@if (user) {
  <h2>{{ user.name }}</h2>
  <p>{{ user.email }}</p>
}
```

---

### Q61. What is `@defer`?

**Answer:** Lazy-loads template blocks to improve initial load performance.

```html
@defer (on viewport) {
  <app-heavy-chart [data]="chartData()" />
} @placeholder {
  <div class="skeleton">Loading chart...</div>
} @loading (minimum 300ms) {
  <spinner />
} @error {
  <p>Failed to load chart</p>
}
```

---

### Q62. What triggers can `@defer` use?

**Answer:** `on idle`, `on viewport`, `on interaction`, `on hover`, `on immediate`, `on timer(500ms)`, and `when condition`.

```html
@defer (on interaction) {
  <app-comments />
}

@defer (when showDetails()) {
  <app-details />
}
```

---

### Q63. What is `ng-template`?

**Answer:** A template fragment that doesn't render until used by structural directives or `ngTemplateOutlet`.

```html
<ng-template #loadingTpl>
  <spinner />
</ng-template>

<ng-container *ngTemplateOutlet="loadingTpl" />
```

---

### Q64. What is `ng-container`?

**Answer:** A logical container that doesn't add DOM elements.

```html
<ng-container>
  @for (tab of tabs(); track tab.id) {
    <app-tab [tab]="tab" />
  }
</ng-container>
```

---

### Q65. What is `ngTemplateOutlet`?

**Answer:** Renders an `ng-template` dynamically.

```typescript
@Component({
  template: `
    <ng-container *ngTemplateOutlet="tpl; context: { name: 'Alice' }" />
    <ng-template #tpl let-name="name">
      <p>Hello, {{ name }}</p>
    </ng-template>
  `,
})
export class TemplateOutletDemo {}
```

---

### Q66. What is lifecycle hook `ngOnInit`?

**Answer:** Called once after first `ngOnChanges`. Use for initialization logic.

```typescript
export class UserListComponent implements OnInit {
  private userService = inject(UserService);
  users = signal<User[]>([]);

  ngOnInit() {
    this.userService.getAll().subscribe(users => this.users.set(users));
  }
}
```

---

### Q67. What is `ngOnDestroy`?

**Answer:** Called before component destruction. Clean up subscriptions and timers.

```typescript
export class TimerComponent implements OnDestroy {
  private intervalId = setInterval(() => this.tick(), 1000);

  ngOnDestroy() {
    clearInterval(this.intervalId);
  }
}
```

---

### Q68. What is `ngOnChanges`?

**Answer:** Called when input properties change (legacy `@Input`). With signal inputs, prefer `effect()` or `computed()`.

```typescript
export class LegacyChild implements OnChanges {
  @Input() data!: Data;

  ngOnChanges(changes: SimpleChanges) {
    if (changes['data']) {
      console.log('Data changed:', changes['data'].currentValue);
    }
  }
}
```

---

### Q69. What is `ngAfterViewInit`?

**Answer:** Called after the component's view (and child views) are initialized.

```typescript
export class ChartComponent implements AfterViewInit {
  @ViewChild('canvas') canvas!: ElementRef<HTMLCanvasElement>;

  ngAfterViewInit() {
    this.renderChart(this.canvas.nativeElement);
  }
}
```

---

### Q70. What is `viewChild()`?

**Answer:** Signal-based query for a child element/component in the template.

```typescript
export class FocusComponent {
  inputEl = viewChild.required<ElementRef<HTMLInputElement>>('searchInput');

  focus() {
    this.inputEl().nativeElement.focus();
  }
}
```

```html
<input #searchInput type="text" />
```

---

### Q71. What is `contentChild()`?

**Answer:** Queries projected content inside the component.

```typescript
export class TabsComponent {
  activeTab = contentChild(TabComponent);
}
```

---

### Q72. What is `@HostBinding`?

**Answer:** Binds a property to the host element. Prefer `host` metadata in Angular 21.

```typescript
@Component({
  selector: 'app-button',
  host: {
    '[class.primary]': 'variant() === "primary"',
    '[attr.disabled]': 'disabled() || null',
    '(click)': 'handleClick()',
  },
  template: `<ng-content />`,
})
export class ButtonComponent {
  variant = input<'primary' | 'secondary'>('primary');
  disabled = input(false);
}
```

---

### Q73. What is `@HostListener`?

**Answer:** Listens to events on the host element. Prefer `host` metadata.

```typescript
@Component({
  host: { '(keydown.enter)': 'submit()' },
  template: `<ng-content />`,
})
export class SubmitHostComponent {
  submit = output<void>();
}
```

---

### Q74. What is `ChangeDetectorRef`?

**Answer:** Manually triggers change detection when needed (rare with signals).

```typescript
export class LegacyComponent {
  private cdr = inject(ChangeDetectorRef);

  updateExternalData(data: Data) {
    this.data = data;
    this.cdr.markForCheck(); // for OnPush components
  }
}
```

---

### Q75. What is component communication via a shared service?

**Answer:** Sibling components communicate through an injectable service (often with signals or RxJS).

```typescript
@Injectable({ providedIn: 'root' })
export class MessageBus {
  private message = signal<string | null>(null);
  readonly current = this.message.asReadonly();

  send(msg: string) { this.message.set(msg); }
}
```

---

### Q76. What is `hostDirectives`?

**Answer:** Applies directive behavior to a component's host without modifying its template.

```typescript
@Directive({ selector: '[tooltip]', standalone: true })
export class TooltipDirective {}

@Component({
  selector: 'app-icon',
  hostDirectives: [{ directive: TooltipDirective, inputs: ['tooltip'] }],
  template: `<ng-content />`,
})
export class IconComponent {}
```

---

### Q77. What is dynamic component loading?

**Answer:** Loading components at runtime using `ViewContainerRef` or `NgComponentOutlet`.

```typescript
@Component({
  template: `<ng-container *ngComponentOutlet="component(); inputs: inputs()" />`,
})
export class DynamicHostComponent {
  component = signal<Type<unknown> | null>(null);
  inputs = signal<Record<string, unknown>>({});
}
```

---

### Q78. What is `NgOptimizedImage`?

**Answer:** A directive for performant image loading with lazy loading and priority hints.

```typescript
import { NgOptimizedImage } from '@angular/common';

@Component({
  imports: [NgOptimizedImage],
  template: `
    <img ngSrc="/hero.jpg" width="800" height="400" priority />
    <img ngSrc="/thumb.jpg" width="100" height="100" loading="lazy" />
  `,
})
export class ImageComponent {}
```

---

### Q79. What is the `async` pipe?

**Answer:** Subscribes to observables and unwraps values in templates; auto-unsubscribes.

```html
@if (users$ | async; as users) {
  @for (user of users; track user.id) {
    <p>{{ user.name }}</p>
  }
}
```

---

### Q80. What is the difference between constructor and `ngOnInit`?

**Answer:** Constructor is for DI only; `ngOnInit` runs after inputs are set — use it for initialization.

```typescript
export class DemoComponent implements OnInit {
  private http = inject(HttpClient); // ✅ constructor phase / field init

  ngOnInit() {
    this.loadData(); // ✅ inputs ready
  }
}
```

---

### Q81. What is a smart vs dumb (presentational) component?

**Answer:** Smart components handle data/state; dumb components receive inputs and emit outputs.

```typescript
// Dumb (presentational)
@Component({
  selector: 'app-user-row',
  template: `<tr><td>{{ user().name }}</td><td><button (click)="select.emit(user())">Select</button></td></tr>`,
})
export class UserRowComponent {
  user = input.required<User>();
  select = output<User>();
}

// Smart (container)
@Component({
  template: `
    @for (u of users(); track u.id) {
      <app-user-row [user]="u" (select)="onSelect($event)" />
    }
  `,
})
export class UserListContainer {
  users = signal<User[]>([]);
  onSelect(user: User) { /* business logic */ }
}
```

---

### Q82. What is `Renderer2`?

**Answer:** Safe DOM manipulation abstraction (especially for SSR).

```typescript
export class SafeDomComponent {
  private renderer = inject(Renderer2);
  private el = inject(ElementRef);

  highlight() {
    this.renderer.addClass(this.el.nativeElement, 'highlight');
  }
}
```

---

### Q83. What is `ElementRef`?

**Answer:** Wrapper around a DOM element. Avoid direct DOM access when possible.

```typescript
export class AutofocusComponent implements AfterViewInit {
  private el = inject(ElementRef<HTMLInputElement>);

  ngAfterViewInit() {
    this.el.nativeElement.focus();
  }
}
```

---

### Q84. What is `PLATFORM_ID`?

**Answer:** Token to detect browser vs server platform (critical for SSR).

```typescript
export class BrowserOnlyService {
  private platformId = inject(PLATFORM_ID);

  getWindowWidth(): number {
    if (isPlatformBrowser(this.platformId)) {
      return window.innerWidth;
    }
    return 0;
  }
}
```

---

### Q85. What is `DOCUMENT` token?

**Answer:** Injectable reference to the document object.

```typescript
export class ThemeService {
  private document = inject(DOCUMENT);

  setDarkMode(enabled: boolean) {
    this.document.body.classList.toggle('dark', enabled);
  }
}
```

---

### Q86. What is regex in templates (Angular 21)?

**Answer:** Angular 21 supports regex literals directly in templates.

```html
@if (email().match(/^[\w.-]+@[\w.-]+\.\w+$/)) {
  <p>Valid email format</p>
} @else {
  <p>Invalid email</p>
}
```

---

### Q87. What is `linkedSignal`?

**Answer:** A writable signal derived from another signal, with custom reset logic.

```typescript
selectedId = signal(1);
selectedItem = linkedSignal({
  source: () => this.items(),
  computation: (items, prev) => {
    return items.find(i => i.id === this.selectedId()) ?? prev?.value ?? items[0];
  },
});
```

---

### Q88. What is `resource()` API?

**Answer:** Manages async data loading with signals (loading/error/value states).

```typescript
userResource = resource({
  request: () => ({ id: this.userId() }),
  loader: ({ request }) => fetch(`/api/users/${request.id}`).then(r => r.json()),
});
```

```html
@if (userResource.isLoading()) { <p>Loading...</p> }
@if (userResource.error()) { <p>Error!</p> }
@if (userResource.hasValue()) {
  <p>{{ userResource.value().name }}</p>
}
```

---

### Q89. What is `afterNextRender`?

**Answer:** Runs code after the next render (browser-only, SSR-safe).

```typescript
export class MapComponent {
  constructor() {
    afterNextRender(() => {
      this.initMap(); // safe DOM access
    });
  }
}
```

---

### Q90. What is `afterRender`?

**Answer:** Runs after every render cycle — use sparingly.

```typescript
constructor() {
  afterRender(() => {
    this.syncScrollPosition();
  });
}
```

---

### Q91. What is component inheritance?

**Answer:** Components can extend base classes (use carefully).

```typescript
abstract class BaseListComponent<T> {
  items = signal<T[]>([]);
  loading = signal(false);
}

@Component({ template: `...` })
export class UserListComponent extends BaseListComponent<User> {}
```

---

### Q92. What is `preserveWhitespaces`?

**Answer:** Compiler option to keep whitespace in templates (usually `false`).

```typescript
@Component({
  preserveWhitespaces: true,
  template: `<span> A </span>`,
})
export class WhitespaceComponent {}
```

---

### Q93. What is `animations` in component metadata?

**Answer:** Declares component-level animations (requires `@angular/animations`).

```typescript
@Component({
  animations: [
    trigger('fade', [
      transition(':enter', [style({ opacity: 0 }), animate('300ms', style({ opacity: 1 }))]),
    ]),
  ],
  template: `<div @fade>Content</div>`,
})
export class AnimatedComponent {}
```

---

### Q94. What is `schemas: [CUSTOM_ELEMENTS_SCHEMA]`?

**Answer:** Allows using custom/web components without Angular knowing their properties.

```typescript
@Component({
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  template: `<my-web-component [attr]="value()"></my-web-component>`,
})
export class WebComponentHost {}
```

---

### Q95. What is `NO_ERRORS_SCHEMA`?

**Answer:** Suppresses unknown element/property errors (use only when necessary).

---

### Q96. What is `exportAs`?

**Answer:** Exposes a template reference variable name for a component/directive.

```typescript
@Directive({ selector: '[appAccordion]', exportAs: 'accordion' })
export class AccordionDirective {
  toggle() { /* ... */ }
}
```

```html
<div appAccordion #acc="accordion">
  <button (click)="acc.toggle()">Toggle</button>
</div>
```

---

### Q97. What is `standalone: false`?

**Answer:** Explicitly marks a component as non-standalone (for legacy NgModule apps).

```typescript
@Component({ standalone: false, selector: 'app-legacy', template: '...' })
export class LegacyComponent {}
```

---

### Q98. What is `changeDetection: OnPush` with signals?

**Answer:** OnPush + signals is the recommended Angular 21 pattern — updates are automatic when signals change.

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<p>{{ label() }}</p>`,
})
export class LabelComponent {
  label = signal('OnPush + Signals');
}
```

---

### Q99. What is template reference variable (`#ref`)?

**Answer:** Local reference to a DOM element or component in the template.

```html
<input #nameInput type="text" />
<button (click)="nameInput.focus()">Focus</button>
```

---

### Q100. What is the `@Component` `host` object?

**Answer:** Declarative host bindings, listeners, and attributes — replaces `@HostBinding`/`@HostListener`.

```typescript
@Component({
  selector: 'app-chip',
  host: {
    'class': 'chip',
    '[class.selected]': 'selected()',
    'role': 'button',
    '(click)': 'toggle()',
  },
  template: `<ng-content />`,
})
export class ChipComponent {
  selected = signal(false);
  toggle() { this.selected.update(v => !v); }
}
```

---

## 3. Directives & Pipes (Q101–Q130)

### Q101. What is the difference between structural and attribute directives?

**Answer:** Structural directives change the DOM layout by adding or removing elements (`@if`, `@for`). Attribute directives change the appearance or behavior of an existing element (`ngClass`, custom highlight).

```typescript
// Structural — controls DOM presence
@if (isVisible()) {
  <p>Shown when true</p>
}

// Attribute — modifies existing element
<div [class.active]="isActive()">Styled div</div>
```

---

### Q102. How do you create a standalone attribute directive in Angular 21?

**Answer:** Use the `@Directive` decorator with `standalone: true` (default) and declare a `selector`. Inject dependencies via `inject()` instead of constructor injection when preferred.

```typescript
import { Directive, ElementRef, inject, input } from '@angular/core';

@Directive({ selector: '[appHighlight]' })
export class HighlightDirective {
  private el = inject(ElementRef);
  color = input('yellow');

  ngOnInit() {
    this.el.nativeElement.style.backgroundColor = this.color();
  }
}
```

---

### Q103. How do signal-based `input()` work on directives?

**Answer:** `input()` creates a reactive signal input that automatically triggers updates in zoneless apps. Use `input.required()` for mandatory inputs.

```typescript
@Directive({ selector: '[appTooltip]' })
export class TooltipDirective {
  text = input.required<string>();
  position = input<'top' | 'bottom'>('top');
}
```

---

### Q104. What is `*ngIf` and how does `@if` replace it in Angular 21?

**Answer:** `*ngIf` is the legacy structural directive; `@if` is the built-in control flow block with `@else` and `@else if` support. New Angular 21 projects should use `@if`.

```html
<!-- Legacy -->
<p *ngIf="user(); else guest">Hello {{ user()!.name }}</p>
<ng-template #guest><p>Guest</p></ng-template>

<!-- Angular 21 -->
@if (user(); as u) {
  <p>Hello {{ u.name }}</p>
} @else {
  <p>Guest</p>
}
```

---

### Q105. How do you build a custom structural directive?

**Answer:** Inject `ViewContainerRef` and `TemplateRef`, then create or clear embedded views programmatically. Prefer built-in `@if`/`@for` unless you need reusable custom logic.

```typescript
@Directive({ selector: '[appUnless]' })
export class UnlessDirective {
  private vcr = inject(ViewContainerRef);
  private tpl = inject(TemplateRef);

  @Input() set appUnless(condition: boolean) {
    this.vcr.clear();
    if (!condition) this.vcr.createEmbeddedView(this.tpl);
  }
}
```

---

### Q106. What is the `NgClass` directive?

**Answer:** `NgClass` dynamically adds or removes CSS classes based on an object, array, or string. With signals, bind directly to `[class]` or `[ngClass]` in templates.

```html
<div [ngClass]="{ active: isActive(), disabled: isDisabled() }">Item</div>
<div [class.selected]="selected()">Simpler alternative</div>
```

---

### Q107. What is the `NgStyle` directive?

**Answer:** `NgStyle` sets inline styles dynamically from an object. Prefer `[style.property]` bindings for single properties in Angular 21.

```html
<div [ngStyle]="{ color: color(), 'font-size.px': size() }">Styled</div>
<div [style.color]="color()">Single property binding</div>
```

---

### Q108. What is `NgTemplateOutlet`?

**Answer:** `NgTemplateOutlet` renders an `ng-template` with an optional context object. Useful for reusable template fragments without extra components.

```html
<ng-template #cardTpl let-title="title">
  <h3>{{ title }}</h3>
</ng-template>
<ng-container *ngTemplateOutlet="cardTpl; context: { title: 'Users' }" />
```

---

### Q109. How do you pass context to `ng-template`?

**Answer:** Use `let-` variables in the template and provide a context object via `ngTemplateOutlet` or directive `createEmbeddedView`.

```html
<ng-template #row let-item let-i="index">
  <span>{{ i }}: {{ item.name }}</span>
</ng-template>
```

---

### Q110. What is a pure pipe?

**Answer:** A pure pipe recalculates only when its input reference changes. Pure pipes are memoized and perform better in zoneless change detection.

```typescript
@Pipe({ name: 'truncate', pure: true })
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 20): string {
    return value.length > limit ? value.slice(0, limit) + '…' : value;
  }
}
```

---

### Q111. What is an impure pipe?

**Answer:** An impure pipe runs on every change detection cycle regardless of input reference. Use sparingly — prefer computed signals for derived state.

```typescript
@Pipe({ name: 'randomColor', pure: false })
export class RandomColorPipe implements PipeTransform {
  transform(seed: number): string {
    return `hsl(${seed % 360}, 70%, 50%)`;
  }
}
```

---

### Q112. How do you create a standalone custom pipe?

**Answer:** Decorate a class with `@Pipe`, set `standalone: true`, implement `PipeTransform`, and import it in the consuming standalone component.

```typescript
@Pipe({ name: 'reverse', standalone: true })
export class ReversePipe implements PipeTransform {
  transform(value: string): string {
    return value.split('').reverse().join('');
  }
}

@Component({
  imports: [ReversePipe],
  template: `{{ name() | reverse }}`,
})
export class DemoComponent {
  name = signal('Angular');
}
```

---

### Q113. Can pipes use `inject()` in Angular 21?

**Answer:** Yes. Pipes can call `inject()` in field initializers to access services, enabling pipes that depend on locale, config, or formatting services.

```typescript
@Pipe({ name: 'currencyLocale' })
export class CurrencyLocalePipe implements PipeTransform {
  private locale = inject(LOCALE_ID);
  transform(amount: number): string {
    return new Intl.NumberFormat(this.locale, { style: 'currency', currency: 'USD' }).format(amount);
  }
}
```

---

### Q114. What does the `DatePipe` do?

**Answer:** `DatePipe` formats dates per locale and timezone. Import `DatePipe` or `CommonModule` in standalone components.

```html
<p>{{ createdAt() | date:'mediumDate' }}</p>
<p>{{ createdAt() | date:'yyyy-MM-dd HH:mm':'UTC' }}</p>
```

---

### Q115. What does the `CurrencyPipe` do?

**Answer:** `CurrencyPipe` formats numbers as currency using locale rules. Pass `currencyCode` and `display` options as parameters.

```html
<span>{{ price() | currency:'USD':'symbol':'1.2-2' }}</span>
```

---

### Q116. What does the `DecimalPipe` do?

**Answer:** `DecimalPipe` formats numbers with locale-specific decimal separators and digit rules via a format string.

```html
<span>{{ ratio() | number:'1.2-2' }}</span>
```

---

### Q117. What does the `PercentPipe` do?

**Answer:** `PercentPipe` multiplies a value by 100 and appends a percent sign using locale formatting.

```html
<span>{{ progress() | percent:'1.0-0' }}</span>
```

---

### Q118. What does the `SlicePipe` do?

**Answer:** `SlicePipe` returns a subset of an array or substring of a string without mutating the original.

```html
<ul>
  @for (item of items() | slice:0:5; track item.id) {
    <li>{{ item.name }}</li>
  }
</ul>
```

---

### Q119. What does the `JsonPipe` do?

**Answer:** `JsonPipe` serializes objects to JSON strings for debugging. Avoid using it in production templates for large objects.

```html
<pre>{{ debugState() | json }}</pre>
```

---

### Q120. What does the `KeyValuePipe` do?

**Answer:** `KeyValuePipe` transforms object or Map entries into a key-value array for iteration. Order is not guaranteed for plain objects.

```html
@for (entry of settings() | keyvalue; track entry.key) {
  <div>{{ entry.key }}: {{ entry.value }}</div>
}
```

---

### Q121. How does the `AsyncPipe` work with Observables in zoneless apps?

**Answer:** `AsyncPipe` subscribes, unwraps the latest value, and triggers change detection via `markForCheck`. It auto-unsubscribes on destroy.

```html
@if (users$ | async; as users) {
  @for (u of users; track u.id) { <p>{{ u.name }}</p> }
}
```

---

### Q122. What is `track` in `@for` and why is it required?

**Answer:** `track` tells Angular how to identify items for efficient DOM reuse. Always provide a stable unique key — never use `$index` for mutable lists.

```html
@for (user of users(); track user.id) {
  <app-user-row [user]="user" />
} @empty {
  <p>No users found.</p>
}
```

---

### Q123. What is `@empty` in `@for`?

**Answer:** `@empty` renders fallback content when the iterated collection is empty. It replaces the `*ngIf` + length check pattern.

```html
@for (item of cart(); track item.sku) {
  <app-cart-item [item]="item" />
} @empty {
  <p>Your cart is empty.</p>
}
```

---

### Q124. What is `hostDirectives` on a directive?

**Answer:** `hostDirectives` composes existing directives onto another directive or component, reusing behavior without inheritance.

```typescript
@Directive({ selector: '[appBtn]', hostDirectives: [FocusableDirective] })
export class BtnDirective {}
```

---

### Q125. What is `exportAs` on a directive?

**Answer:** `exportAs` exposes a directive instance to template reference variables, enabling imperative access from the template.

```typescript
@Directive({ selector: '[appMenu]', exportAs: 'menu' })
export class MenuDirective {
  open() { /* ... */ }
  close() { /* ... */ }
}
```

```html
<div appMenu #m="menu"><button (click)="m.open()">Open</button></div>
```

---

### Q126. How do directives participate in zoneless change detection?

**Answer:** Directives using signal inputs or `effect()` automatically schedule updates without Zone.js. Avoid manual DOM polling in impure pipes or directives.

```typescript
@Directive({ selector: '[appPulse]' })
export class PulseDirective {
  active = input(false);
  private el = inject(ElementRef);

  constructor() {
    effect(() => {
      this.el.nativeElement.classList.toggle('pulse', this.active());
    });
  }
}
```

---

### Q127. What is a `ControlValueAccessor` directive pattern?

**Answer:** `ControlValueAccessor` bridges custom form controls to Angular forms by implementing write, change, and touch callbacks.

```typescript
@Directive({ selector: '[appRating]', providers: [{
  provide: NG_VALUE_ACCESSOR, useExisting: RatingDirective, multi: true,
}] })
export class RatingDirective implements ControlValueAccessor {
  writeValue(v: number) { /* set stars */ }
  registerOnChange(fn: (v: number) => void) { /* store fn */ }
  registerOnTouched(fn: () => void) { /* store fn */ }
}
```

---

### Q128. How do you unit-test a standalone pipe with Vitest?

**Answer:** Instantiate the pipe directly or use `TestBed` with minimal setup. Vitest runs pipe tests without Karma.

```typescript
import { describe, it, expect } from 'vitest';
import { TruncatePipe } from './truncate.pipe';

describe('TruncatePipe', () => {
  const pipe = new TruncatePipe();
  it('truncates long strings', () => {
    expect(pipe.transform('Hello World', 5)).toBe('Hello…');
  });
});
```

---

### Q129. What is the `@for` `track $index` anti-pattern?

**Answer:** Tracking by `$index` causes unnecessary DOM re-creation when items are inserted or reordered. Always track by a stable business identifier.

```html
<!-- Avoid -->
@for (item of list(); track $index) { <div>{{ item }}</div> }

<!-- Prefer -->
@for (item of list(); track item.id) { <div>{{ item.name }}</div> }
```

---

### Q130. How do you migrate `*ngFor` to `@for`?

**Answer:** Replace `*ngFor="let item of items; trackBy: trackById"` with `@for (item of items(); track item.id)` and use `@empty` for empty states.

```html
<!-- Before -->
<li *ngFor="let item of items(); trackBy: trackById">{{ item.name }}</li>

<!-- After -->
@for (item of items(); track item.id) {
  <li>{{ item.name }}</li>
}
```

---

## 4. Services & Dependency Injection (Q131–Q160)

### Q131. What is a service in Angular?

**Answer:** A service is an injectable class that encapsulates reusable business logic, data access, or state shared across components. Services are tree-shakable when `providedIn: 'root'`.

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  getUsers() { return this.http.get<User[]>('/api/users'); }
}
```

---

### Q132. What is `providedIn: 'root'`?

**Answer:** Registers the service at the root injector, creating a singleton for the entire app. Enables tree-shaking if the service is never injected.

```typescript
@Injectable({ providedIn: 'root' })
export class ConfigService {
  apiUrl = signal('/api/v1');
}
```

---

### Q133. What is `inject()` and when should you use it?

**Answer:** `inject()` retrieves dependencies from the current injection context. Use it in constructors, field initializers, factory functions, and `runInInjectionContext`.

```typescript
@Component({ selector: 'app-dashboard', template: `<p>Ready</p>` })
export class DashboardComponent {
  private auth = inject(AuthService);
  user = this.auth.currentUser;
}
```

---

### Q134. What is the difference between `inject()` and constructor injection?

**Answer:** Both resolve the same tokens; `inject()` works outside constructors (e.g., `effect()`, utility functions) while constructor injection is the classic pattern.

```typescript
// Constructor injection
constructor(private http: HttpClient) {}

// inject() — usable in field initializers
private http = inject(HttpClient);
```

---

### Q135. What is `InjectionToken`?

**Answer:** An `InjectionToken` creates a typed token for non-class values like config objects, strings, or feature flags.

```typescript
export const API_URL = new InjectionToken<string>('API_URL');

bootstrapApplication(AppComponent, {
  providers: [{ provide: API_URL, useValue: 'https://api.example.com' }],
});
```

---

### Q136. How do you provide a service at the component level?

**Answer:** Add the service to the component's `providers` array to create a new instance per component subtree.

```typescript
@Component({
  selector: 'app-editor',
  providers: [EditorStateService],
  template: `<app-canvas />`,
})
export class EditorComponent {}
```

---

### Q137. What is `useClass` provider?

**Answer:** `useClass` maps a token to a concrete class, optionally aliasing an interface token to an implementation.

```typescript
providers: [
  { provide: Logger, useClass: ConsoleLogger },
]
```

---

### Q138. What is `useValue` provider?

**Answer:** `useValue` supplies a static value for a token — ideal for config constants and feature toggles.

```typescript
providers: [
  { provide: 'APP_VERSION', useValue: '21.0.0' },
]
```

---

### Q139. What is `useFactory` provider?

**Answer:** `useFactory` invokes a factory function to create the dependency, with optional `deps` for injected parameters.

```typescript
providers: [{
  provide: Storage,
  useFactory: (platformId: object) =>
    isPlatformBrowser(platformId) ? localStorage : new MemoryStorage(),
  deps: [PLATFORM_ID],
}]
```

---

### Q140. What is `useExisting` provider?

**Answer:** `useExisting` aliases one token to an already-registered instance, ensuring a single shared object.

```typescript
providers: [
  LoggerService,
  { provide: AbstractLogger, useExisting: LoggerService },
]
```

---

### Q141. What is `EnvironmentInjector`?

**Answer:** The root-level injector created at bootstrap. `createEnvironmentInjector` builds child environment injectors for lazy-loaded routes or micro-frontends.

```typescript
const childInjector = createEnvironmentInjector(
  [{ provide: FeatureConfig, useValue: { enabled: true } }],
  inject(EnvironmentInjector),
);
```

---

### Q142. What is `runInInjectionContext`?

**Answer:** Executes a function with a valid injection context so `inject()` can be called outside constructors or class bodies.

```typescript
runInInjectionContext(injector, () => {
  const http = inject(HttpClient);
  http.get('/api/ping').subscribe();
});
```

---

### Q143. What is `DestroyRef`?

**Answer:** `DestroyRef` signals component/directive destruction. Use `onDestroy()` to register cleanup callbacks instead of implementing `ngOnDestroy`.

```typescript
export class DataComponent {
  private destroyRef = inject(DestroyRef);

  constructor() {
    const sub = someObservable$.subscribe();
    this.destroyRef.onDestroy(() => sub.unsubscribe());
  }
}
```

---

### Q144. What is `takeUntilDestroyed`?

**Answer:** An RxJS operator that completes a subscription when the host is destroyed. Requires an injection context or `DestroyRef`.

```typescript
private destroyRef = inject(DestroyRef);

ngOnInit() {
  this.data$.pipe(takeUntilDestroyed(this.destroyRef)).subscribe();
}
```

---

### Q145. What is hierarchical dependency injection?

**Answer:** Angular walks up the injector tree — component → parent component → route → root — to resolve a token. Child injectors can shadow parent providers.

```typescript
@Component({ providers: [ThemeService] }) // child instance
export class PanelComponent {}

@Component({ providers: [ThemeService] }) // separate instance
export class SidebarComponent {}
```

---

### Q146. What is `Optional` injection?

**Answer:** `@Optional()` or `inject(Token, { optional: true })` returns `null` if the token is not provided instead of throwing.

```typescript
private analytics = inject(AnalyticsService, { optional: true });

track(event: string) {
  this.analytics?.track(event);
}
```

---

### Q147. What is `Self`, `SkipSelf`, and `Host`?

**Answer:** These modifiers control injector traversal: `Self` limits to the current element, `SkipSelf` skips the current, `Host` stops at the host component.

```typescript
constructor(@Host() private parent: ParentService) {}
// or
private parent = inject(ParentService, { host: true });
```

---

### Q148. What is `APP_INITIALIZER`?

**Answer:** A multi-provider token that runs factory functions before app bootstrap completes — useful for loading config or auth tokens.

```typescript
provideAppInitializer(() => {
  const config = inject(ConfigService);
  return config.load();
}),
```

---

### Q149. What is multi-provider pattern with `multi: true`?

**Answer:** Register multiple values for the same token; consumers inject an array of all registered providers.

```typescript
export const APP_CONFIG = new InjectionToken<Config[]>('APP_CONFIG');

providers: [
  { provide: APP_CONFIG, useValue: { feature: 'auth' }, multi: true },
  { provide: APP_CONFIG, useValue: { feature: 'analytics' }, multi: true },
]
```

---

### Q150. How does `HttpClient` auto-provision work in Angular 21?

**Answer:** `HttpClient` is automatically provided when you import from `@angular/common/http` — no need to call `provideHttpClient()` unless customizing interceptors.

```typescript
import { HttpClient } from '@angular/common/http';

@Injectable({ providedIn: 'root' })
export class ApiService {
  private http = inject(HttpClient); // works out of the box
}
```

---

### Q151. What is `providedIn: 'platform'`?

**Answer:** Creates a singleton shared across multiple bootstrapped Angular applications on the same page — rare, used for micro-frontend scenarios.

```typescript
@Injectable({ providedIn: 'platform' })
export class SharedAuthService {}
```

---

### Q152. What is `Injector.create`?

**Answer:** Creates a standalone injector with its own provider list, useful for testing or dynamic component creation outside `TestBed`.

```typescript
const injector = Injector.create({
  providers: [{ provide: UserService, useClass: MockUserService }],
});
const service = injector.get(UserService);
```

---

### Q153. What is `forwardRef`?

**Answer:** `forwardRef` resolves circular dependencies between classes referenced before they are defined.

```typescript
providers: [
  { provide: 'Parent', useExisting: forwardRef(() => ChildService) },
]
```

---

### Q154. What is `importProvidersFrom`?

**Answer:** Converts NgModule `providers` into standalone `EnvironmentProviders` for use in `bootstrapApplication`. Less needed in Angular 21.

```typescript
bootstrapApplication(AppComponent, {
  providers: [importProvidersFrom(LegacyModule)],
});
```

---

### Q155. What is `ENVIRONMENT_INITIALIZER`?

**Answer:** Similar to `APP_INITIALIZER` but runs per environment injector — useful in lazy-loaded feature injectors.

```typescript
{
  provide: ENVIRONMENT_INITIALIZER,
  useValue: () => inject(FeatureService).init(),
  multi: true,
}
```

---

### Q156. How do you mock services in Vitest?

**Answer:** Override providers in `TestBed.configureTestingModule` or create a test injector with `useValue` mocks.

```typescript
TestBed.configureTestingModule({
  providers: [{ provide: UserService, useValue: { getUsers: () => of([]) } }],
});
```

---

### Q157. What is `assertInInjectionContext`?

**Answer:** A runtime guard that throws if `inject()` is called outside a valid injection context, aiding debugging in library code.

```typescript
export function getHttp(): HttpClient {
  assertInInjectionContext(getHttp);
  return inject(HttpClient);
}
```

---

### Q158. What is `ProviderToken`?

**Answer:** The base type for all DI tokens including classes, `InjectionToken`, and strings. `inject()` accepts any `ProviderToken<T>`.

```typescript
const TOKEN = new InjectionToken<string>('TOKEN');
const value = inject(TOKEN);
```

---

### Q159. What is `bootstrapApplication` providers array?

**Answer:** The root provider configuration for standalone apps — replaces `AppModule` providers. Use `provide*` functions for common features.

```typescript
bootstrapApplication(AppComponent, {
  providers: [
    provideRouter(routes),
    provideClientHydration(),
  ],
});
```

---

### Q160. What is service-based state vs signal store?

**Answer:** A service holding `signal()` or `computed()` state is the Angular 21 idiomatic lightweight store, replacing many NgRx use cases for local state.

```typescript
@Injectable({ providedIn: 'root' })
export class CartStore {
  private items = signal<CartItem[]>([]);
  readonly count = computed(() => this.items().length);
  add(item: CartItem) { this.items.update(list => [...list, item]); }
}
```

---

## 5. Routing & Navigation (Q161–Q190)

### Q161. How do you set up routing in a standalone Angular 21 app?

**Answer:** Define a `Routes` array and pass it to `provideRouter()` in `bootstrapApplication`. Components are standalone and lazy-loaded via `loadComponent`.

```typescript
export const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'users', loadComponent: () => import('./users/users.component') },
];

bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes)],
});
```

---

### Q162. What is `loadComponent` lazy loading?

**Answer:** `loadComponent` dynamically imports a standalone component, splitting it into a separate bundle loaded on navigation.

```typescript
{
  path: 'admin',
  loadComponent: () => import('./admin/admin.component').then(m => m.AdminComponent),
}
```

---

### Q163. What is `loadChildren` vs `loadComponent`?

**Answer:** `loadChildren` lazy-loads a route configuration (or NgModule); `loadComponent` lazy-loads a single standalone component. Prefer `loadComponent` in Angular 21.

```typescript
// Modern — loadComponent
{ path: 'settings', loadComponent: () => import('./settings.component') }

// Legacy — loadChildren with routes
{ path: 'legacy', loadChildren: () => import('./legacy.routes') }
```

---

### Q164. What is `RouterLink`?

**Answer:** `RouterLink` directive creates navigation links that update the URL without full page reload. Use `routerLink` with signal-friendly property binding.

```html
<a routerLink="/users">Users</a>
<a [routerLink]="['/users', user().id]">Profile</a>
```

---

### Q165. What is `RouterLinkActive`?

**Answer:** Adds CSS classes to active links. Use `routerLinkActive` and optional `routerLinkActiveOptions`.

```html
<a routerLink="/dashboard" routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }">
  Dashboard
</a>
```

---

### Q166. What are route parameters?

**Answer:** Dynamic URL segments defined with `:param` syntax, read via `ActivatedRoute` or the `input()` router binding.

```typescript
// routes
{ path: 'users/:id', component: UserDetailComponent }

// component
id = input.required<string>(); // with withComponentInputBinding()
```

---

### Q167. What is `withComponentInputBinding()`?

**Answer:** A router feature that maps route params, query params, and data directly to component `input()` signals or `@Input()` properties.

```typescript
provideRouter(routes, withComponentInputBinding());

@Component({ selector: 'app-user' })
export class UserComponent {
  id = input.required<string>(); // bound from :id param
}
```

---

### Q168. What are query parameters?

**Answer:** Optional URL parameters after `?` used for filters, pagination, or tabs. Read via `queryParams` on `ActivatedRoute` or input binding.

```typescript
page = input<string>(); // from ?page=2
sort = input<string>(); // from ?sort=name
```

---

### Q169. What is `router.navigate()`?

**Answer:** Programmatic navigation via the `Router` service. Supports commands array, query params, and fragments.

```typescript
private router = inject(Router);

goToUser(id: string) {
  this.router.navigate(['/users', id], { queryParams: { tab: 'posts' } });
}
```

---

### Q170. What is a route guard?

**Answer:** Guards control whether a route can be activated, deactivated, or loaded. Functional guards are preferred in Angular 21.

```typescript
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  return auth.isLoggedIn() || inject(Router).createUrlTree(['/login']);
};
```

---

### Q171. What is `CanActivateFn`?

**Answer:** A functional guard returning `boolean`, `UrlTree`, or `Observable`/`Promise` thereof. Injected via `inject()`.

```typescript
{ path: 'admin', canActivate: [authGuard], component: AdminComponent }
```

---

### Q172. What is `CanMatchFn`?

**Answer:** Determines if a route config matches the URL — useful for feature-flag-based routing before lazy loading.

```typescript
export const featureGuard: CanMatchFn = () => inject(FeatureFlags).isEnabled('beta');
```

---

### Q173. What is a resolver?

**Answer:** Resolvers prefetch data before route activation. Functional resolvers return Observables, Promises, or values.

```typescript
export const userResolver: ResolveFn<User> = (route) => {
  return inject(UserService).getById(route.paramMap.get('id')!);
};
```

---

### Q174. What is route data?

**Answer:** Static metadata on a route config accessible via `ActivatedRoute.data` or component input binding.

```typescript
{ path: 'about', component: AboutComponent, data: { title: 'About Us' } }
```

---

### Q175. What are child routes?

**Answer:** Nested routes rendered inside a parent component's `<router-outlet>`. Define a `children` array in the parent route.

```typescript
{
  path: 'settings',
  component: SettingsShellComponent,
  children: [
    { path: 'profile', component: ProfileComponent },
    { path: 'security', component: SecurityComponent },
  ],
}
```

---

### Q176. What is `router-outlet`?

**Answer:** A placeholder directive where the router renders the matched route component. Named outlets support multiple parallel views.

```html
<router-outlet />
<!-- Named outlet -->
<router-outlet name="sidebar" />
```

---

### Q177. What is `withViewTransitions()`?

**Answer:** Enables native browser View Transitions API for animated route changes in supporting browsers.

```typescript
provideRouter(routes, withViewTransitions());
```

---

### Q178. What is `withEnabledBlockingInitialNavigation()`?

**Answer:** Blocks initial render until the first navigation completes — useful for SSR or auth redirects on startup.

```typescript
provideRouter(routes, withEnabledBlockingInitialNavigation());
```

---

### Q179. What is `withInMemoryScrolling`?

**Answer:** Configures scroll restoration and anchor scrolling on navigation.

```typescript
provideRouter(routes, withInMemoryScrolling({
  scrollPositionRestoration: 'enabled',
  anchorScrolling: 'enabled',
}));
```

---

### Q180. What is `Router.events`?

**Answer:** An Observable stream of router lifecycle events like `NavigationStart`, `NavigationEnd`, and `NavigationCancel`.

```typescript
private router = inject(Router);

constructor() {
  this.router.events.pipe(
    filter(e => e instanceof NavigationEnd),
  ).subscribe(e => console.log('Navigated to', e.urlAfterRedirects));
}
```

---

### Q181. What is a wildcard route?

**Answer:** A `**` path catches unmatched URLs, typically redirecting to a 404 page.

```typescript
{ path: '**', component: NotFoundComponent }
// or
{ path: '**', redirectTo: 'not-found' }
```

---

### Q182. What is `redirectTo`?

**Answer:** Redirects one path to another without rendering a component. Supports path matching options.

```typescript
{ path: '', redirectTo: 'home', pathMatch: 'full' }
{ path: 'old-path', redirectTo: 'new-path' }
```

---

### Q183. What is `runGuardsAndResolvers`?

**Answer:** Controls when guards and resolvers re-run on same-route navigation — `'paramsChange'`, `'always'`, etc.

```typescript
{
  path: 'users/:id',
  component: UserComponent,
  runGuardsAndResolvers: 'paramsChange',
}
```

---

### Q184. What is `CanDeactivateFn`?

**Answer:** Prevents navigation away from a route — e.g., unsaved form changes confirmation.

```typescript
export const unsavedGuard: CanDeactivateFn<EditComponent> = (component) => {
  return component.isDirty() ? confirm('Discard changes?') : true;
};
```

---

### Q185. What is `RouterModule` vs `provideRouter`?

**Answer:** `RouterModule.forRoot()` is the NgModule approach; `provideRouter()` is the standalone Angular 21 equivalent.

```typescript
// Angular 21
bootstrapApplication(AppComponent, { providers: [provideRouter(routes)] });
```

---

### Q186. How do you preload lazy routes?

**Answer:** Use `withPreloading(PreloadAllModules)` or a custom `PreloadingStrategy` to load lazy chunks in the background.

```typescript
provideRouter(routes, withPreloading(PreloadAllModules));
```

---

### Q187. What is `ActivatedRoute`?

**Answer:** Provides access to route params, query params, data, and child routes for the currently activated route.

```typescript
private route = inject(ActivatedRoute);

ngOnInit() {
  const id = this.route.snapshot.paramMap.get('id');
}
```

---

### Q188. What is `paramMap` vs `params`?

**Answer:** `paramMap` returns a `ParamMap` with `get()` method; `params` is a legacy Observable of the raw params object. Prefer `paramMap`.

```typescript
this.route.paramMap.subscribe(map => {
  const id = map.get('id');
});
```

---

### Q189. What is auxiliary (named) routing?

**Answer:** Named outlets allow multiple router outlets in one view, each with independent route segments.

```typescript
{ path: 'chat', outlet: 'sidebar', component: ChatComponent }
```

```html
<router-outlet />
<router-outlet name="sidebar" />
```

---

### Q190. How do you test routing with Vitest?

**Answer:** Use `provideRouter` with test routes and `RouterTestingHarness` or `navigateByUrl` in `TestBed`.

```typescript
await TestBed.configureTestingModule({
  providers: [provideRouter([{ path: 'test', component: TestComponent }])],
}).compileComponents();

const router = TestBed.inject(Router);
await router.navigateByUrl('/test');
```

---

## 6. Forms (Q191–Q230)

### Q191. What are the two form approaches in Angular?

**Answer:** Template-driven forms use directives in templates (`ngModel`); reactive forms use explicit `FormGroup`/`FormControl` in the class. Angular 21 adds Signal Forms as a third signals-native option.

```typescript
// Reactive
form = new FormGroup({ email: new FormControl('', Validators.required) });

// Signal Forms (Angular 21)
email = formControl('');
```

---

### Q192. What are Signal Forms in Angular 21?

**Answer:** Signal Forms bind form fields directly to signals with built-in validation and two-way reactivity, designed for zoneless apps.

```typescript
import { formControl, formGroup } from '@angular/forms/signals';

profile = formGroup({
  name: formControl(''),
  email: formControl('', { validators: [Validators.required, Validators.email] }),
});
```

---

### Q193. What is `formControl()` in Signal Forms?

**Answer:** Creates a signal-backed form control with optional validators and async validators. Value changes update the signal graph automatically.

```typescript
const name = formControl('', { validators: [Validators.required] });
name.set('Alice');
console.log(name.value()); // 'Alice'
console.log(name.valid()); // true
```

---

### Q194. What is `formGroup()` in Signal Forms?

**Answer:** Groups multiple `formControl()` instances into a composite form with aggregate validity and value signals.

```typescript
const login = formGroup({
  email: formControl('', { validators: [Validators.required] }),
  password: formControl('', { validators: [Validators.minLength(8)] }),
});
console.log(login.valid()); // false until both valid
```

---

### Q195. What is `FormControl` in reactive forms?

**Answer:** Tracks the value, validation status, and user interaction state of a single form field.

```typescript
email = new FormControl('', {
  validators: [Validators.required, Validators.email],
  nonNullable: true,
});
```

---

### Q196. What is `FormGroup`?

**Answer:** A collection of named `FormControl` instances representing a form section with combined validity.

```typescript
form = new FormGroup({
  name: new FormControl(''),
  email: new FormControl(''),
});
```

---

### Q197. What is `FormBuilder`?

**Answer:** A service that simplifies creating `FormGroup`, `FormControl`, and `FormArray` instances with a concise API.

```typescript
private fb = inject(FormBuilder);

form = this.fb.group({
  name: ['', Validators.required],
  email: ['', [Validators.required, Validators.email]],
});
```

---

### Q198. What is `FormArray`?

**Answer:** Manages a dynamic array of `FormControl`, `FormGroup`, or nested `FormArray` — ideal for repeatable fields.

```typescript
skills = this.fb.array([
  this.fb.control('TypeScript'),
  this.fb.control('Angular'),
]);
```

---

### Q199. What is `Validators.required`?

**Answer:** Built-in synchronous validator ensuring the control has a non-empty value.

```typescript
name = new FormControl('', Validators.required);
```

---

### Q200. What is `Validators.email`?

**Answer:** Validates that the control value matches a basic email format pattern.

```typescript
email = new FormControl('', [Validators.required, Validators.email]);
```

---

### Q201. What is a custom validator?

**Answer:** A function returning `ValidationErrors | null` for reusable validation logic.

```typescript
function noSpaces(control: AbstractControl): ValidationErrors | null {
  return control.value?.includes(' ') ? { noSpaces: true } : null;
}

username = new FormControl('', [Validators.required, noSpaces]);
```

---

### Q202. What is an async validator?

**Answer:** Returns `Observable` or `Promise` of errors — used for server-side checks like username availability.

```typescript
email = new FormControl('', [Validators.required], [uniqueEmailValidator()]);
```

---

### Q203. What is `formControlName`?

**Answer:** Binds a reactive form control to a template input by name within a `[formGroup]` context.

```html
<form [formGroup]="form">
  <input formControlName="email" type="email" />
</form>
```

---

### Q204. What is `formGroupName`?

**Answer:** Binds a nested `FormGroup` within a parent form, used for grouped fields.

```html
<div formGroupName="address">
  <input formControlName="city" />
</div>
```

---

### Q205. What is `formArrayName`?

**Answer:** Binds a `FormArray` in the template for dynamic list rendering with `formControlName` index.

```html
<div formArrayName="skills">
  @for (skill of skills.controls; track $index; let i = $index) {
    <input [formControlName]="i" />
  }
</div>
```

---

### Q206. What is `ngModel` and is it still used?

**Answer:** `ngModel` provides template-driven two-way binding. Still supported but reactive or Signal Forms are preferred for complex forms in Angular 21.

```html
<input [(ngModel)]="name" name="name" required />
```

---

### Q207. What is `model()` for form two-way binding?

**Answer:** `model()` creates a writable signal for two-way binding with `[(model)]` — the signal-native alternative to `ngModel`.

```typescript
search = model('');

@Component({
  template: `<input [(model)]="search" />`,
})
export class SearchComponent {
  search = model('');
}
```

---

### Q208. How do you display validation errors?

**Answer:** Check `control.invalid && control.touched` in the template or use Signal Forms' `errors()` signal.

```html
@if (form.controls.email.invalid && form.controls.email.touched) {
  <span class="error">Valid email required</span>
}
```

---

### Q209. What is `markAllAsTouched()`?

**Answer:** Marks every control in a `FormGroup` as touched, triggering validation display on submit.

```typescript
onSubmit() {
  this.form.markAllAsTouched();
  if (this.form.invalid) return;
  this.save(this.form.value);
}
```

---

### Q210. What is `setValue` vs `patchValue`?

**Answer:** `setValue` requires all controls; `patchValue` updates only specified controls partially.

```typescript
this.form.setValue({ name: 'Alice', email: 'a@b.com' });
this.form.patchValue({ email: 'new@b.com' });
```

---

### Q211. What is `valueChanges`?

**Answer:** An Observable emitting whenever a control or group value changes — useful for reactive side effects.

```typescript
this.form.controls.search.valueChanges.pipe(
  debounceTime(300),
  takeUntilDestroyed(),
).subscribe(q => this.search(q));
```

---

### Q212. What is `statusChanges`?

**Answer:** Emits when validation status changes between `VALID`, `INVALID`, `PENDING`, or `DISABLED`.

```typescript
this.form.statusChanges.subscribe(status => {
  this.submitEnabled.set(status === 'VALID');
});
```

---

### Q213. What is `disable()` and `enable()` on controls?

**Answer:** Programmatically disable or enable controls, excluding their values from `form.value` by default.

```typescript
this.form.controls.country.disable();
this.form.controls.country.enable();
```

---

### Q214. What is `nonNullable` option?

**Answer:** Typed reactive forms option ensuring disabled/reset controls return defined types instead of `null`.

```typescript
name = new FormControl('', { nonNullable: true });
// type is FormControl<string>, not FormControl<string | null>
```

---

### Q215. What is typed reactive forms?

**Answer:** Angular infers `FormGroup` value and raw value types from the control structure for compile-time safety.

```typescript
form = new FormGroup({
  age: new FormControl(0, { nonNullable: true }),
});
// form.value.age is number
```

---

### Q216. What is `FormRecord`?

**Answer:** A `FormGroup`-like structure with dynamic string keys, useful for key-value form data.

```typescript
const settings = new FormRecord<FormControl<boolean>>({});
settings.addControl('darkMode', new FormControl(true, { nonNullable: true }));
```

---

### Q217. How do Signal Forms handle validation display?

**Answer:** Signal Forms expose `valid()`, `invalid()`, `errors()`, and `touched()` as signals for direct template binding.

```html
@if (email.invalid() && email.touched()) {
  <span>{{ email.errors()?.['required'] ? 'Required' : 'Invalid email' }}</span>
}
```

---

### Q218. What is `updateOn` validation strategy?

**Answer:** Controls when validation runs: `'change'` (default), `'blur'`, or `'submit'`.

```typescript
email = new FormControl('', {
  validators: [Validators.required],
  updateOn: 'blur',
});
```

---

### Q219. What is cross-field validation?

**Answer:** Validation at the `FormGroup` level comparing multiple control values, e.g., password confirmation.

```typescript
function passwordMatch(group: AbstractControl): ValidationErrors | null {
  const pass = group.get('password')?.value;
  const confirm = group.get('confirm')?.value;
  return pass === confirm ? null : { mismatch: true };
}
```

---

### Q220. What is `ControlValueAccessor` in forms?

**Answer:** Interface enabling custom form controls to integrate with `FormControl` and `ngModel`.

```typescript
@Component({
  providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: StarRatingComponent, multi: true }],
})
export class StarRatingComponent implements ControlValueAccessor { /* ... */ }
```

---

### Q221. What is `NgForm`?

**Answer:** The template-driven form directive created by `<form>` with `ngModel`. Exposes `valid`, `value`, and submit events.

```html
<form #f="ngForm" (ngSubmit)="save(f.value)">
  <input name="title" ngModel required />
</form>
```

---

### Q222. What is `form.status`?

**Answer:** Aggregate status of a form group: `VALID`, `INVALID`, `PENDING`, or `DISABLED`.

```html
<button [disabled]="form.status !== 'VALID'">Submit</button>
```

---

### Q223. How do you reset a form?

**Answer:** Call `reset()` on `FormGroup` or individual controls, optionally passing new initial values.

```typescript
this.form.reset({ name: '', email: '' });
```

---

### Q224. What is `getRawValue()`?

**Answer:** Returns all form values including disabled controls, unlike `value` which excludes disabled fields.

```typescript
const allData = this.form.getRawValue();
```

---

### Q225. How do you bind Signal Forms in templates?

**Answer:** Use the signal form control directly with `[field]` binding or dedicated Signal Forms directives.

```html
<input [field]="profile.controls.name" />
<input [field]="profile.controls.email" type="email" />
```

---

### Q226. What is dynamic form generation?

**Answer:** Building `FormGroup` or `formGroup()` structures at runtime from configuration metadata.

```typescript
const group: Record<string, FormControl> = {};
fields.forEach(f => { group[f.key] = new FormControl(f.default); });
this.form = new FormGroup(group);
```

---

### Q227. What is `AbstractControl`?

**Answer:** Base class for `FormControl`, `FormGroup`, and `FormArray` sharing `value`, `valid`, and `errors` APIs.

```typescript
function logErrors(control: AbstractControl) {
  console.log(control.errors);
}
```

---

### Q228. How do you test forms with Vitest?

**Answer:** Instantiate the component, set control values programmatically, and assert validity and emitted values.

```typescript
it('requires email', () => {
  const fixture = TestBed.createComponent(SignupComponent);
  fixture.componentInstance.form.controls.email.setValue('');
  expect(fixture.componentInstance.form.invalid).toBe(true);
});
```

---

### Q229. What is `form.value` vs `form.get()`?

**Answer:** `form.value` returns all values as an object; `form.get('name')` returns a specific `AbstractControl` reference.

```typescript
const nameControl = this.form.get('name');
const allValues = this.form.value;
```

---

### Q230. When should you choose Signal Forms over reactive forms?

**Answer:** Choose Signal Forms for new zoneless apps needing signal-native reactivity and simpler templates. Use reactive forms for mature patterns or complex dynamic forms.

```typescript
// Signal Forms — Angular 21 greenfield
const search = formControl('');
const results = computed(() => filterItems(search.value()));
```

---

## 7. HTTP, RxJS & State (Q231–Q270)

### Q231. How is `HttpClient` provided in Angular 21?

**Answer:** `HttpClient` is auto-provided when imported. Use `provideHttpClient()` only when adding interceptors or custom configuration.

```typescript
import { HttpClient } from '@angular/common/http';

@Injectable({ providedIn: 'root' })
export class ApiService {
  private http = inject(HttpClient);
}
```

---

### Q232. What is `provideHttpClient()`?

**Answer:** Registers `HttpClient` with optional features like `withInterceptors`, `withFetch`, or `withJsonpSupport`.

```typescript
provideHttpClient(withInterceptors([authInterceptor, loggingInterceptor]));
```

---

### Q233. What is a functional HTTP interceptor?

**Answer:** An `HttpInterceptorFn` that transforms requests/responses using `inject()` — the Angular 21 preferred pattern.

```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();
  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));
};
```

---

### Q234. What is `HttpClient.get()`?

**Answer:** Performs an HTTP GET request returning an `Observable` of the typed response body.

```typescript
getUsers(): Observable<User[]> {
  return this.http.get<User[]>('/api/users');
}
```

---

### Q235. What is `HttpClient.post()`?

**Answer:** Sends data to the server via POST, typically for creating resources.

```typescript
createUser(user: User): Observable<User> {
  return this.http.post<User>('/api/users', user);
}
```

---

### Q236. What is `HttpClient.put()` and `patch()`?

**Answer:** `put` replaces a resource; `patch` partially updates it. Both return typed Observables.

```typescript
updateUser(id: string, data: Partial<User>) {
  return this.http.patch<User>(`/api/users/${id}`, data);
}
```

---

### Q237. What is `HttpClient.delete()`?

**Answer:** Removes a resource at the specified URL, optionally with body or params.

```typescript
deleteUser(id: string) {
  return this.http.delete<void>(`/api/users/${id}`);
}
```

---

### Q238. What is `HttpParams`?

**Answer:** Immutable builder for URL query parameters with proper encoding.

```typescript
const params = new HttpParams().set('page', '1').set('limit', '20');
this.http.get<User[]>('/api/users', { params });
```

---

### Q239. What is `HttpHeaders`?

**Answer:** Immutable HTTP headers builder for custom request metadata.

```typescript
const headers = new HttpHeaders({ 'X-Api-Key': 'abc123' });
this.http.get('/api/data', { headers });
```

---

### Q240. What is `withFetch()` in `provideHttpClient`?

**Answer:** Uses the native `fetch` API instead of `XMLHttpRequest` as the HTTP backend.

```typescript
provideHttpClient(withFetch());
```

---

### Q241. What is `httpResource()` in Angular 21?

**Answer:** A signal-based HTTP resource that wraps request/response lifecycle with loading, error, and value signals.

```typescript
users = httpResource<User[]>(() => '/api/users');

// Template: users.value(), users.isLoading(), users.error()
```

---

### Q242. What is `resource()` API?

**Answer:** A generic async resource primitive loading data via a loader function, exposing `value`, `status`, and `error` signals.

```typescript
userResource = resource({
  request: () => this.userId(),
  loader: ({ request: id }) => fetch(`/api/users/${id}`).then(r => r.json()),
});
```

---

### Q243. What is RxJS `Observable`?

**Answer:** A lazy push-based collection emitting values over time. Angular HTTP and events heavily use Observables.

```typescript
const obs$ = new Observable<number>(subscriber => {
  subscriber.next(1);
  subscriber.complete();
});
```

---

### Q244. What is a `Subject`?

**Answer:** A multicast Observable that can emit values to multiple subscribers and act as both observer and observable.

```typescript
private search$ = new Subject<string>();

onSearch(term: string) { this.search$.next(term); }
```

---

### Q245. What is `BehaviorSubject`?

**Answer:** A Subject that stores the current value and emits it immediately to new subscribers — common for state holders.

```typescript
private state$ = new BehaviorSubject<User[]>([]);
readonly users$ = this.state$.asObservable();
```

---

### Q246. What is the `map` operator?

**Answer:** Transforms each emitted value synchronously in an Observable pipeline.

```typescript
this.http.get<ApiResponse<User[]>>('/api/users').pipe(
  map(res => res.data),
);
```

---

### Q247. What is the `switchMap` operator?

**Answer:** Cancels the previous inner Observable when a new outer value arrives — ideal for search-as-you-type.

```typescript
this.searchTerm$.pipe(
  debounceTime(300),
  switchMap(term => this.http.get(`/api/search?q=${term}`)),
);
```

---

### Q248. What is the `catchError` operator?

**Answer:** Handles errors in the Observable stream, returning a fallback Observable or rethrowing.

```typescript
this.http.get('/api/data').pipe(
  catchError(err => { console.error(err); return of([]); }),
);
```

---

### Q249. What is the `tap` operator?

**Answer:** Performs side effects (logging, caching) without modifying the stream values.

```typescript
this.http.get<User[]>('/api/users').pipe(
  tap(users => console.log('Fetched', users.length)),
);
```

---

### Q250. What is `forkJoin`?

**Answer:** Waits for all Observables to complete and emits their last values as an array or object.

```typescript
forkJoin({
  users: this.http.get<User[]>('/api/users'),
  roles: this.http.get<Role[]>('/api/roles'),
}).subscribe(({ users, roles }) => { /* both ready */ });
```

---

### Q251. What is `combineLatest`?

**Answer:** Emits whenever any source Observable emits, combining latest values from all sources.

```typescript
combineLatest([this.filter$, this.sort$]).pipe(
  switchMap(([filter, sort]) => this.loadData(filter, sort)),
);
```

---

### Q252. What is `debounceTime`?

**Answer:** Delays emissions until a specified silence period — prevents excessive API calls on rapid input.

```typescript
this.input$.pipe(debounceTime(300)).subscribe(value => this.search(value));
```

---

### Q253. What is `distinctUntilChanged`?

**Answer:** Suppresses consecutive duplicate emissions, useful after `debounceTime` or for state comparisons.

```typescript
this.route.paramMap.pipe(
  map(p => p.get('id')),
  distinctUntilChanged(),
).subscribe(id => this.load(id));
```

---

### Q254. What is `shareReplay`?

**Answer:** Multicasts and replays a specified number of emissions to late subscribers — caches HTTP responses.

```typescript
private users$ = this.http.get<User[]>('/api/users').pipe(shareReplay(1));
```

---

### Q255. What is `toSignal()`?

**Answer:** Converts an Observable to a read-only signal, bridging RxJS streams into signal-based components.

```typescript
private users$ = this.userService.getUsers();
users = toSignal(this.users$, { initialValue: [] as User[] });
```

---

### Q256. What is `toObservable()`?

**Answer:** Converts a signal to an Observable that emits whenever the signal value changes.

```typescript
filter = signal('');
filter$ = toObservable(this.filter);

constructor() {
  this.filter$.pipe(switchMap(f => this.search(f))).subscribe();
}
```

---

### Q257. What is NgRx and is it still needed?

**Answer:** NgRx provides Redux-style global state with actions, reducers, and effects. For many Angular 21 apps, signal stores in services are sufficient; NgRx suits large teams with complex state.

```typescript
// Lightweight signal store alternative
@Injectable({ providedIn: 'root' })
export class UiStore {
  sidebarOpen = signal(false);
  toggle() { this.sidebarOpen.update(v => !v); }
}
```

---

### Q258. What is `@ngrx/signals`?

**Answer:** NgRx's signal-based store API (`signalStore`) combining signals with entity management and RxJS methods.

```typescript
export const UsersStore = signalStore(
  { providedIn: 'root' },
  withState({ users: [] as User[] }),
  withMethods((store) => ({ add(user: User) { patchState(store, { users: [...store.users(), user] }); } })),
);
```

---

### Q259. What is optimistic UI update?

**Answer:** Update local state immediately before the server confirms, rolling back on error.

```typescript
async deleteItem(id: string) {
  this.items.update(list => list.filter(i => i.id !== id));
  try { await firstValueFrom(this.api.delete(id)); }
  catch { this.items.update(list => [...list, removed]); }
}
```

---

### Q260. What is error handling in HTTP?

**Answer:** Use `catchError` in the pipe or subscribe with `error` callback; display errors via signals.

```typescript
error = signal<string | null>(null);

load() {
  this.http.get('/api/data').pipe(
    catchError(err => { this.error.set(err.message); return EMPTY; }),
  ).subscribe(data => this.data.set(data));
}
```

---

### Q261. What is `retry` operator?

**Answer:** Resubscribes to the source Observable on error for a specified number of attempts.

```typescript
this.http.get('/api/data').pipe(retry(3), catchError(() => of(null)));
```

---

### Q262. What is `firstValueFrom`?

**Answer:** Converts the first emitted value of an Observable to a Promise — useful in async/await code.

```typescript
const users = await firstValueFrom(this.http.get<User[]>('/api/users'));
```

---

### Q263. What is `lastValueFrom`?

**Answer:** Converts the last emitted value (on complete) to a Promise.

```typescript
const result = await lastValueFrom(this.http.post('/api/save', data));
```

---

### Q264. What is request cancellation?

**Answer:** Unsubscribing from an HTTP Observable cancels the in-flight request. `switchMap` auto-cancels prior requests.

```typescript
private sub?: Subscription;

search(q: string) {
  this.sub?.unsubscribe();
  this.sub = this.http.get(`/api/search?q=${q}`).subscribe();
}
```

---

### Q265. What is `HttpContext`?

**Answer:** Passes metadata through the HTTP pipeline readable by interceptors without polluting headers.

```typescript
const CACHED = new HttpContextToken<boolean>(() => false);
this.http.get('/api/data', { context: new HttpContext().set(CACHED, true) });
```

---

### Q266. What is state management with `computed()`?

**Answer:** Derive read-only state from source signals without manual synchronization.

```typescript
items = signal<CartItem[]>([]);
total = computed(() => this.items().reduce((sum, i) => sum + i.price, 0));
```

---

### Q267. What is `exhaustMap`?

**Answer:** Ignores new source emissions while an inner Observable is active — prevents duplicate form submissions.

```typescript
this.submit$.pipe(
  exhaustMap(data => this.http.post('/api/submit', data)),
).subscribe();
```

---

### Q268. What is `mergeMap` vs `switchMap`?

**Answer:** `mergeMap` runs inner Observables concurrently; `switchMap` cancels the previous inner subscription. Choose based on concurrency needs.

```typescript
// Concurrent downloads
ids$.pipe(mergeMap(id => this.http.get(`/api/item/${id}`)));

// Latest search only
term$.pipe(switchMap(t => this.http.get(`/api/search?q=${t}`)));
```

---

### Q269. How do you test HTTP with Vitest?

**Answer:** Use `provideHttpClientTesting()` and `HttpTestingController` to mock and flush requests.

```typescript
const httpMock = TestBed.inject(HttpTestingController);
service.getUsers().subscribe();
const req = httpMock.expectOne('/api/users');
req.flush([{ id: '1', name: 'Alice' }]);
httpMock.verify();
```

---

### Q270. What is the recommended state pattern in Angular 21?

**Answer:** Use signal-based stores in services with `signal`, `computed`, and `resource()` for async data. Reserve NgRx for complex cross-feature global state.

```typescript
@Injectable({ providedIn: 'root' })
export class TodoStore {
  private todos = signal<Todo[]>([]);
  readonly pending = computed(() => this.todos().filter(t => !t.done));
  add(todo: Todo) { this.todos.update(list => [...list, todo]); }
}
```

---

## 8. Signals & Reactivity (Q271–Q310)

### Q271. What is a signal in Angular?

**Answer:** A signal is a reactive primitive holding a value and notifying consumers when it changes. Signals are the foundation of Angular 21's reactivity model.

```typescript
count = signal(0);
increment() { this.count.update(n => n + 1); }
```

---

### Q272. What is `signal()`?

**Answer:** Creates a writable signal with an initial value. Read via `()`, write via `set()` or `update()`.

```typescript
const name = signal('Alice');
name.set('Bob');
name.update(n => n.toUpperCase());
```

---

### Q273. What is `computed()`?

**Answer:** Creates a read-only derived signal that recalculates when its dependencies change.

```typescript
firstName = signal('John');
lastName = signal('Doe');
fullName = computed(() => `${this.firstName()} ${this.lastName()}`);
```

---

### Q274. What is `effect()`?

**Answer:** Runs side effects when signal dependencies change. Must be created in an injection context.

```typescript
constructor() {
  effect(() => {
    console.log('Count:', this.count());
  });
}
```

---

### Q275. What is `untracked()`?

**Answer:** Reads signals inside `effect()` without registering them as dependencies — prevents infinite loops.

```typescript
effect(() => {
  const id = this.userId();
  untracked(() => this.logService.track(id));
});
```

---

### Q276. What is `linkedSignal()`?

**Answer:** A writable signal linked to a source signal with optional custom equality and computation logic.

```typescript
items = signal([1, 2, 3]);
selected = linkedSignal(() => this.items()[0]);
```

---

### Q277. What is `input()` signal input?

**Answer:** Declares a component input as a signal, enabling reactive template bindings without `ngOnChanges`.

```typescript
@Component({ selector: 'app-badge' })
export class BadgeComponent {
  label = input.required<string>();
  color = input('blue');
}
```

---

### Q278. What is `output()`?

**Answer:** Declares a component output as a typed event emitter using the functional API.

```typescript
@Component({ selector: 'app-button' })
export class ButtonComponent {
  clicked = output<void>();
  onClick() { this.clicked.emit(); }
}
```

---

### Q279. What is `model()`?

**Answer:** Creates a two-way bindable writable signal for parent-child synchronization.

```typescript
@Component({ selector: 'app-toggle' })
export class ToggleComponent {
  checked = model(false);
}
```

```html
<app-toggle [(checked)]="isEnabled" />
```

---

### Q280. What is `viewChild()` signal query?

**Answer:** A signal-based view query that updates reactively when the queried element appears or changes.

```typescript
inputEl = viewChild<ElementRef<HTMLInputElement>>('inputRef');

focus() { this.inputEl()?.nativeElement.focus(); }
```

---

### Q281. What is `contentChild()` signal query?

**Answer:** Queries projected content as a signal, replacing `@ContentChild` decorator.

```typescript
header = contentChild<TemplateRef<void>>('headerTpl');
```

---

### Q282. What is `viewChildren()`?

**Answer:** Returns a signal of all matching view children as a `Signal<ReadonlyArray<T>>`.

```typescript
items = viewChildren(ItemComponent);
total = computed(() => this.items().length);
```

---

### Q283. What is signal-based change detection?

**Answer:** Angular tracks signal reads during template rendering and marks components dirty only when those signals change — no Zone.js needed.

```typescript
@Component({ template: `<p>{{ count() }}</p>` })
export class CounterComponent {
  count = signal(0); // changing this triggers targeted update
}
```

---

### Q284. What is `ChangeDetectionStrategy.OnPush` with signals?

**Answer:** OnPush components update when signal inputs change, events fire, or `markForCheck` is called. Signals make OnPush the natural default.

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<p>{{ data().name }}</p>`,
})
export class CardComponent {
  data = input.required<User>();
}
```

---

### Q285. What is `resource()` status signal?

**Answer:** `resource()` exposes `status()` values: `'idle'`, `'loading'`, `'resolved'`, `'error'`, and `'reloading'`.

```typescript
data = resource({ loader: () => fetchData() });

// data.status() === 'loading' | 'resolved' | 'error'
```

---

### Q286. What is `httpResource()`?

**Answer:** Specialized `resource()` for HTTP GET requests with automatic URL-based reloading.

```typescript
post = httpResource<Post>(() => `/api/posts/${this.id()}`);
```

---

### Q287. What is `toSignal()` initial value?

**Answer:** `toSignal(obs$, { initialValue })` provides a fallback before the Observable emits, avoiding undefined.

```typescript
users = toSignal(this.userService.users$, { initialValue: [] as User[] });
```

---

### Q288. What is `toObservable()` requireSync?

**Answer:** `toObservable` emits synchronously on subscribe if `requireSync: true` and the signal has been read.

```typescript
count = signal(5);
count$ = toObservable(this.count, { requireSync: true });
```

---

### Q289. Can you write to a `computed()` signal?

**Answer:** No. `computed()` returns a read-only signal. Use `linkedSignal()` or a writable `signal()` for mutable derived state.

```typescript
double = computed(() => this.count() * 2);
// double.set(10) — ERROR: read-only
```

---

### Q290. What is signal equality comparison?

**Answer:** Signals use `Object.is` by default. Pass a custom `equal` function to `signal()` or `computed()` for deep comparison.

```typescript
const state = signal({ x: 1 }, { equal: (a, b) => a.x === b.x });
```

---

### Q291. What is `signal.update()` vs `signal.set()`?

**Answer:** `set()` replaces the value; `update()` receives the current value and returns the new value.

```typescript
count.set(10);
count.update(n => n + 1);
```

---

### Q292. What is `asReadonly()` on signals?

**Answer:** Exposes a read-only view of a writable signal, preventing external mutation.

```typescript
private _items = signal<Item[]>([]);
readonly items = this._items.asReadonly();
```

---

### Q293. What is `inject()` inside `effect()`?

**Answer:** Effects run in an injection context, allowing `inject()` for services. Avoid creating new effects inside effects.

```typescript
effect(() => {
  const theme = inject(ThemeService).current();
  document.body.dataset['theme'] = theme;
});
```

---

### Q294. What is `afterNextRender`?

**Answer:** Schedules a callback after the next render cycle — safe for DOM access in SSR-aware apps.

```typescript
constructor() {
  afterNextRender(() => {
    this.chart.init(this.canvasRef.nativeElement);
  });
}
```

---

### Q295. What is `afterRender`?

**Answer:** Runs after every render pass. Use sparingly; prefer `afterNextRender` for one-time DOM setup.

```typescript
afterRender(() => {
  this.syncScrollPosition();
});
```

---

### Q296. What is `DestroyRef` with effects?

**Answer:** Effects are automatically destroyed with their host. Manual effects can use `effect()` return cleanup or `DestroyRef`.

```typescript
const ref = effect(() => { /* ... */ });
ref.destroy(); // manual cleanup
```

---

### Q297. What is reactive template binding with signals?

**Answer:** Call signals as functions in templates: `{{ count() }}`, `[value]="name()"`, `(click)="count.update(n => n+1)"`.

```html
<p>Count: {{ count() }}</p>
<button (click)="count.update(n => n + 1)">+</button>
```

---

### Q298. What is `resource()` request function?

**Answer:** The `request` function returns a value that triggers reload when changed — similar to a computed dependency.

```typescript
user = resource({
  request: () => this.userId(),
  loader: ({ request: id }) => fetchUser(id),
});
```

---

### Q299. What is signal interop with RxJS?

**Answer:** Use `toSignal()` and `toObservable()` to bridge paradigms. Prefer signals for component state, RxJS for complex async streams.

```typescript
private search$ = new Subject<string>();
results = toSignal(this.search$.pipe(switchMap(s => this.api.search(s))), { initialValue: [] });
```

---

### Q300. What is a signal graph?

**Answer:** The DAG of signal dependencies: writable signals → computed → effects/templates. Angular propagates changes efficiently through this graph.

```typescript
a = signal(1);
b = computed(() => this.a() * 2);
c = computed(() => this.b() + 10);
// changing a() updates b() and c()
```

---

### Q301. What is `mutate()` on signals?

**Answer:** Angular signals do not have `mutate()`. Use `update()` with immutable patterns or modify object properties then `set()` a new reference.

```typescript
this.items.update(list => [...list, newItem]);
```

---

### Q302. What is `signalStore` from NgRx signals?

**Answer:** A declarative store built on Angular signals with plugins for entities, methods, and RxJS integration.

```typescript
export const CounterStore = signalStore(
  withState({ count: 0 }),
  withMethods(store => ({ increment: () => patchState(store, { count: store.count() + 1 }) })),
);
```

---

### Q303. What is `patchState`?

**Answer:** Partially updates a signal store's state without replacing the entire state object.

```typescript
patchState(store, { loading: true });
patchState(store, (state) => ({ count: state.count + 1 }));
```

---

### Q304. What is `rxMethod` in NgRx signals?

**Answer:** Bridges RxJS Observables into signal store methods with automatic subscription management.

```typescript
withMethods((store, usersService = inject(UsersService)) => ({
  load: rxMethod<void>(pipe(
    switchMap(() => usersService.getAll()),
    tap(users => patchState(store, { users })),
  )),
}))
```

---

### Q305. What is `resource().reload()`?

**Answer:** Manually triggers a resource to re-fetch its data, useful after mutations.

```typescript
this.userResource.reload();
```

---

### Q306. What is `resource().hasValue()`?

**Answer:** Signal indicating whether the resource has successfully resolved at least once.

```typescript
@if (data.hasValue()) {
  <p>{{ data.value().title }}</p>
}
```

---

### Q307. What is `input()` transform option?

**Answer:** Transforms raw input values before they become signal values, e.g., string to number.

```typescript
size = input(0, { transform: (v: string | number) => Number(v) });
```

---

### Q308. What is `outputFromObservable()`?

**Answer:** Creates an output from an Observable, bridging RxJS events to the `output()` API.

```typescript
scrolled = outputFromObservable(fromEvent(window, 'scroll').pipe(map(() => window.scrollY)));
```

---

### Q309. What is `input.required()`?

**Answer:** Marks an input as mandatory; Angular throws at compile/runtime if the parent does not provide it.

```typescript
userId = input.required<string>();
```

---

### Q310. Why are signals preferred over `BehaviorSubject` for component state?

**Answer:** Signals integrate with Angular's template and change detection natively, require less boilerplate, and avoid manual subscription management.

```typescript
// Signal — no subscription needed
count = signal(0);
template: `{{ count() }}`

// BehaviorSubject — needs async pipe or manual sub
count$ = new BehaviorSubject(0);
template: `{{ count$ | async }}`
```

---

## 9. Change Detection & Performance (Q311–Q340)

### Q311. What is change detection in Angular?

**Answer:** The process of synchronizing component state with the DOM. In Angular 21 zoneless apps, signals and events drive targeted updates instead of Zone.js patching.

```typescript
@Component({ template: `<p>{{ message() }}</p>` })
export class AppComponent {
  message = signal('Hello');
  update() { this.message.set('Updated'); } // triggers re-render
}
```

---

### Q312. What is zoneless change detection?

**Answer:** Angular 21 can run without Zone.js, updating views only when signals change, events fire, or explicit `markForCheck` occurs.

```typescript
bootstrapApplication(AppComponent, {
  providers: [provideZonelessChangeDetection()],
});
```

---

### Q313. What is `provideZonelessChangeDetection()`?

**Answer:** Enables zoneless mode at bootstrap, removing Zone.js overhead and relying on signals for reactivity.

```typescript
bootstrapApplication(AppComponent, {
  providers: [provideZonelessChangeDetection()],
});
```

---

### Q314. What is `ChangeDetectionStrategy.Default`?

**Answer:** Legacy strategy checking the component tree broadly. With Zone.js disabled, behaves closer to OnPush.

```typescript
@Component({ changeDetection: ChangeDetectionStrategy.Default })
export class LegacyComponent {}
```

---

### Q315. What is `ChangeDetectionStrategy.OnPush`?

**Answer:** Limits checks to input changes, events, observables with async pipe, and signal updates. Recommended for all Angular 21 components.

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<p>{{ data().value }}</p>`,
})
export class OptimizedComponent {
  data = input.required<{ value: string }>();
}
```

---

### Q316. What is `ChangeDetectorRef.markForCheck()`?

**Answer:** Marks an OnPush component and ancestors for checking in the next cycle — needed for async updates outside signals.

```typescript
private cdr = inject(ChangeDetectorRef);

async load() {
  this.data = await fetchData();
  this.cdr.markForCheck();
}
```

---

### Q317. What is `ChangeDetectorRef.detach()`?

**Answer:** Detaches a component's change detector from the tree, preventing automatic checks until `reattach()`.

```typescript
ngOnInit() { this.cdr.detach(); }
updateManually() { this.cdr.detectChanges(); }
```

---

### Q318. What is `track` in `@for` for performance?

**Answer:** Stable `track` expressions minimize DOM creation/destruction, critical for large lists in zoneless apps.

```html
@for (item of items(); track item.id) {
  <app-row [data]="item" />
}
```

---

### Q319. What is `@defer` for performance?

**Answer:** `@defer` lazily renders template blocks, reducing initial bundle and improving LCP.

```html
@defer (on viewport) {
  <app-heavy-chart [data]="chartData()" />
} @placeholder {
  <div class="skeleton" />
}
```

---

### Q320. What is `NgOptimizedImage`?

**Answer:** A directive that optimizes image loading with `ngSrc`, priority hints, and lazy loading built-in.

```html
<img ngSrc="/hero.jpg" width="800" height="400" priority />
```

---

### Q321. What is `NgComponentOutlet`?

**Answer:** Dynamically renders a component without routing, useful for plugin or widget systems.

```html
<ng-container *ngComponentOutlet="dynamicComponent; inputs: { data: item() }" />
```

---

### Q322. What is tree-shaking in Angular?

**Answer:** Build tooling removes unused code from bundles. Standalone components and `providedIn: 'root'` maximize tree-shaking.

```typescript
@Injectable({ providedIn: 'root' }) // removed from bundle if never injected
export class UnusedService {}
```

---

### Q323. What is lazy loading for performance?

**Answer:** Split routes into separate chunks loaded on demand, reducing initial JavaScript payload.

```typescript
{ path: 'reports', loadComponent: () => import('./reports.component') }
```

---

### Q324. What is the `async` pipe performance benefit?

**Answer:** The async pipe uses `markForCheck` efficiently and auto-unsubscribes, preventing memory leaks in OnPush components.

```html
@if (data$ | async; as data) { <app-chart [data]="data" /> }
```

---

### Q325. What is virtual scrolling with `CdkVirtualScrollViewport`?

**Answer:** Renders only visible list items in the DOM, supporting thousands of rows with minimal performance cost.

```html
<cdk-virtual-scroll-viewport itemSize="48" style="height: 400px">
  <div *cdkVirtualFor="let item of items(); trackBy: trackById">{{ item.name }}</div>
</cdk-virtual-scroll-viewport>
```

---

### Q326. What is `OnPush` with immutable data?

**Answer:** OnPush detects input changes by reference. Always pass new object/array references when updating data.

```typescript
// Triggers update
this.items.set([...this.items(), newItem]);

// May NOT trigger update
this.items().push(newItem);
```

---

### Q327. What is `provideCheckNoChangesMode()`?

**Answer:** Development mode that runs change detection twice to detect side effects in templates — catches impure patterns.

```typescript
bootstrapApplication(AppComponent, {
  providers: [provideCheckNoChangesMode({ exhaustive: true })],
});
```

---

### Q328. What is SSR performance benefit?

**Answer:** Server-side rendering delivers HTML immediately, improving First Contentful Paint before JavaScript hydrates.

```bash
ng add @angular/ssr
ng build && node dist/my-app/server/server.mjs
```

---

### Q329. What is hydration?

**Answer:** Reuses server-rendered DOM on the client instead of re-creating it, reducing startup work.

```typescript
bootstrapApplication(AppComponent, {
  providers: [provideClientHydration()],
});
```

---

### Q330. What is `provideClientHydration(withEventReplay())`?

**Answer:** Replays user events (clicks, typing) that occurred before hydration completed, preventing lost interactions.

```typescript
provideClientHydration(withEventReplay());
```

---

### Q331. What is bundle analysis?

**Answer:** Inspect build output to find large dependencies. Use `ng build --stats-json` and webpack-bundle-analyzer.

```bash
ng build --stats-json
npx webpack-bundle-analyzer dist/my-app/stats.json
```

---

### Q332. What is `pure: true` pipe performance?

**Answer:** Pure pipes are memoized per input reference, recalculating only when inputs change — essential for template performance.

```typescript
@Pipe({ name: 'expensive', pure: true })
export class ExpensivePipe implements PipeTransform {
  transform(data: Data[]): Result { return heavyCompute(data); }
}
```

---

### Q333. What is `effect()` performance consideration?

**Answer:** Effects run after render; avoid heavy computation in effects. Use `computed()` for derived values instead.

```typescript
// Good — derived value
total = computed(() => this.items().reduce((s, i) => s + i.price, 0));

// Avoid — heavy work in effect
effect(() => { this.heavyProcess(this.items()); });
```

---

### Q334. What is `host` binding performance?

**Answer:** Declarative `host` bindings in `@Component` are more efficient than imperative `Renderer2` DOM manipulation.

```typescript
@Component({
  host: { '[class.active]': 'isActive()' },
  template: `<ng-content />`,
})
```

---

### Q335. What is `RunGuardsAndResolvers` performance impact?

**Answer:** Resolvers blocking navigation can delay route rendering. Prefer `resource()` for non-blocking data loading.

```typescript
// Non-blocking — render immediately, load in component
user = resource({ loader: () => fetchUser(this.id()) });
```

---

### Q336. What is `preconnect` and `preload` for fonts/assets?

**Answer:** Resource hints in `index.html` reduce latency for critical assets.

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preload" href="/fonts/inter.woff2" as="font" crossorigin />
```

---

### Q337. What is component co-location for performance?

**Answer:** Keep related logic, template, and styles together in standalone components to enable better tree-shaking and lazy loading.

```typescript
@Component({
  selector: 'app-widget',
  templateUrl: './widget.component.html',
  styleUrl: './widget.component.css',
})
export class WidgetComponent {}
```

---

### Q338. What is `signals` vs `zone.js` performance?

**Answer:** Zone.js patches all async APIs causing broad change detection. Signals enable surgical updates, reducing unnecessary DOM work.

```typescript
// Zoneless — only components reading count() re-render
count = signal(0);
```

---

### Q339. What is `esbuild` builder performance?

**Answer:** Angular 21 uses esbuild-based application builder for faster dev server startup and production builds.

```bash
ng build --configuration=production
# Uses @angular/build:application builder
```

---

### Q340. What is the `@defer` prefetch strategy?

**Answer:** `@defer (prefetch on idle)` loads the deferred block's code during browser idle time before the trigger fires.

```html
@defer (on viewport; prefetch on idle) {
  <app-comments [postId]="id()" />
}
```

## 10. Testing with Vitest (Q341–Q370)

### Q341. What is Vitest in Angular 21?

**Answer:** Default unit test runner replacing Karma/Jasmine for new projects.

```json
"test": { "builder": "@angular/build:unit-test" }
```

---

### Q342. How do you run tests?

**Answer:** Use `ng test` for watch mode or `ng test --no-watch` for CI single-run execution with Vitest.

```bash
ng test
ng test --no-watch --coverage
```

---

### Q343. What is a basic component test?

**Answer:** Configure `TestBed`, create a `ComponentFixture`, trigger change detection, and assert DOM or component state.

```typescript
import { describe, it, expect } from 'vitest';
import { TestBed } from '@angular/core/testing';
import { CounterComponent } from './counter.component';

describe('CounterComponent', () => {
  it('increments', () => {
    const fixture = TestBed.createComponent(CounterComponent);
    fixture.componentInstance.increment();
    fixture.detectChanges();
    expect(fixture.nativeElement.textContent).toContain('1');
  });
});
```

---

### Q344. What is `TestBed.configureTestingModule`?

**Answer:** Configures the Angular testing module with imports, providers, and declarations before `compileComponents()`.

```typescript
await TestBed.configureTestingModule({
  imports: [CounterComponent],
}).compileComponents();
```

---

### Q345. What is `ComponentFixture`?

**Answer:** Wraps a component instance with `detectChanges()`, `whenStable()`, and access to `nativeElement`.

```typescript
const fixture = TestBed.createComponent(AppComponent);
fixture.detectChanges();
```

---

### Q346. What is `fixture.componentInstance`?

**Answer:** Direct access to the component class instance for setting signals and calling methods in tests.

```typescript
const cmp = fixture.componentInstance;
cmp.count.set(5);
fixture.detectChanges();
```

---

### Q347. What is `By` from `@angular/platform-browser`?

**Answer:** CSS selector utility for querying `DebugElement` instances in component tests.

```typescript
const btn = fixture.debugElement.query(By.css('button'));
btn.triggerEventHandler('click', null);
```

---

### Q348. What is `DebugElement`?

**Answer:** A wrapper around a DOM element providing Angular-specific testing APIs like `triggerEventHandler` and `query`.

```typescript
const el = fixture.debugElement.query(By.directive(HighlightDirective));
expect(el).toBeTruthy();
```

---

### Q349. How to test signal components?

**Answer:** Set signal values on `componentInstance`, call `detectChanges()`, and assert the rendered output.

```typescript
it('updates signal', () => {
  const f = TestBed.createComponent(SignalCmp);
  f.componentInstance.value.set('test');
  f.detectChanges();
  expect(f.nativeElement.textContent).toContain('test');
});
```

---

### Q350. How to test `input()`?

**Answer:** Use `fixture.componentRef.setInput()` to set signal input values in tests.

```typescript
fixture.componentRef.setInput('title', 'Hello');
fixture.detectChanges();
expect(fixture.nativeElement.textContent).toContain('Hello');
```

---

### Q351. How to test `output()`?

**Answer:** Subscribe to the output emitter and verify it fires with expected values after user interaction.

```typescript
const emitted: string[] = [];
cmp.clicked.subscribe(v => emitted.push(v));
cmp.notify();
expect(emitted).toEqual(['ok']);
```

---

### Q352. How to test services?

**Answer:** Inject the service via `TestBed.inject()` and assert method return values or side effects.

```typescript
const svc = TestBed.inject(UserService);
svc.getAll().subscribe(users => expect(users.length).toBeGreaterThan(0));
```

---

### Q353. How to mock services?

**Answer:** Override the service provider with `useValue` containing mock implementations using `vi.fn()`.

```typescript
providers: [{ provide: UserService, useValue: { getAll: () => of([{ id: 1, name: 'A' }]) } }]
```

---

### Q354. How to test HTTP?

**Answer:** Provide `provideHttpClientTesting()`, inject `HttpTestingController`, and flush mock responses.

```typescript
TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting()] });
const httpMock = TestBed.inject(HttpTestingController);
const svc = TestBed.inject(ApiService);
svc.getUsers().subscribe();
const req = httpMock.expectOne('/api/users');
req.flush([{ id: 1 }]);
httpMock.verify();
```

---

### Q355. What is `HttpTestingController`?

**Answer:** Test utility that records HTTP requests and allows flushing controlled responses.

```typescript
const req = httpMock.expectOne(r => r.url.includes('/users'));
expect(req.request.method).toBe('GET');
req.flush([{ id: 1, name: 'Alice' }]);
```

---

### Q356. How to test route guards?

**Answer:** Run the functional guard inside `TestBed.runInInjectionContext()` with mocked dependencies.

```typescript
TestBed.configureTestingModule({ providers: [AuthService, provideRouter([])] });
const result = TestBed.runInInjectionContext(() => authGuard({} as any, {} as any));
expect(result).toBe(true);
```

---

### Q357. How to test pipes?

**Answer:** Instantiate the pipe class directly and call `transform()` without `TestBed`.

```typescript
const pipe = new TruncatePipe();
expect(pipe.transform('hello world', 5)).toBe('hello…');
```

---

### Q358. How to test directives?

**Answer:** Create a host component that uses the directive and assert DOM changes.

```typescript
@Component({ template: `<div appHighlight>Text</div>`, imports: [HighlightDirective] })
class Host {}

const fixture = TestBed.createComponent(Host);
expect(fixture.nativeElement.querySelector('div')?.style.backgroundColor).toBe('yellow');
```

---

### Q359. What is `fakeAsync`?

**Answer:** Runs async test code in a virtual zone, allowing synchronous control of timers with `tick()`.

```typescript
it('waits', fakeAsync(() => {
  let done = false;
  setTimeout(() => done = true, 1000);
  tick(1000);
  expect(done).toBe(true);
}));
```

---

### Q360. What is `tick`?

**Answer:** Advances the virtual timer in `fakeAsync` tests by the specified milliseconds.

```typescript
tick(500); // advance virtual timer by 500ms
```

---

### Q361. What is `flush`?

**Answer:** Flushes all pending macro- and micro-tasks in a `fakeAsync` test zone.

```typescript
flush(); // execute all pending timers
```

---

### Q362. What is `waitForAsync`?

**Answer:** Wraps setup or tests that return Promises, waiting for async compilation before proceeding.

```typescript
beforeEach(waitForAsync(() => {
  TestBed.configureTestingModule({ imports: [AppComponent] }).compileComponents();
}));
```

---

### Q363. How to migrate Karma to Vitest?

**Answer:** Use the Angular schematic to convert existing Karma/Jasmine tests to Vitest.

```bash
ng generate @angular/core:karma-to-vitest
```

---

### Q364. What is Vitest `describe`/`it`/`expect`?

**Answer:** Vitest uses Jest-compatible globals for organizing and asserting tests.

```typescript
describe('math', () => it('adds', () => expect(1 + 1).toBe(2)));
```

---

### Q365. What is snapshot testing?

**Answer:** Captures rendered HTML and compares against a stored snapshot to detect unintended UI changes.

```typescript
expect(fixture.nativeElement.innerHTML).toMatchSnapshot();
```

---

### Q366. How to test OnPush components?

**Answer:** Update signal inputs via `setInput()` or mutate signals, then call `detectChanges()`.

```typescript
fixture.componentRef.setInput('data', newData);
fixture.detectChanges();
expect(fixture.nativeElement.textContent).toContain('updated');
```

---

### Q367. How to test `effect()`?

**Answer:** Create the component in `TestBed`, call `detectChanges()`, and assert side effects occurred.

```typescript
TestBed.configureTestingModule({ imports: [EffectComponent] });
const f = TestBed.createComponent(EffectComponent);
f.detectChanges();
expect(sideEffectSpy).toHaveBeenCalled();
```

---

### Q368. How to test router navigation?

**Answer:** Spy on `Router.navigate` and verify it was called with expected route commands.

```typescript
const router = TestBed.inject(Router);
const spy = vi.spyOn(router, 'navigate');
component.go();
expect(spy).toHaveBeenCalledWith(['/home']);
```

---

### Q369. What is `vi.fn()` mocking?

**Answer:** Vitest spy function tracking calls and return values for mock service methods.

```typescript
const save = vi.fn().mockResolvedValue({ id: 1 });
providers: [{ provide: ApiService, useValue: { save } }]
```

---

### Q370. What is Angular 21 testing best practice?

**Answer:** Use Vitest, test behavior not implementation, use `provideHttpClientTesting`, set signal inputs via `setInput`.

```typescript
fixture.componentRef.setInput('user', mockUser);
fixture.detectChanges();
expect(screen.getByText('Alice')).toBeTruthy();
```

---

## 11. SSR, Hydration & Build (Q371–Q400)

### Q371. What is SSR in Angular?

**Answer:** Render HTML on server for faster FCP and SEO.

```bash
ng new my-app --ssr
```

---

### Q372. What is `provideServerRendering`?

**Answer:** Configures server-side rendering providers in the server bootstrap configuration.

```typescript
// app.config.server.ts
export const config: ApplicationConfig = {
  providers: [provideServerRendering()],
};
```

---

### Q373. What is hydration?

**Answer:** Reuse server HTML and attach client behavior.

```typescript
provideClientHydration()
```

---

### Q374. What is `provideClientHydration`?

**Answer:** Enables client-side hydration so Angular reuses server-rendered DOM instead of recreating it.

```typescript
bootstrapApplication(AppComponent, {
  providers: [provideClientHydration(withEventReplay())],
});
```

---

### Q375. What is `withEventReplay`?

**Answer:** Captures early user events before hydration completes.

```typescript
provideClientHydration(withEventReplay())
```

---

### Q376. What is `ngSkipHydration`?

**Answer:** Opts out a DOM subtree from hydration when server and client output intentionally differ.

```html
<div ngSkipHydration><canvas-chart /></div>
```

---

### Q377. What is platform check for SSR?

**Answer:** Use `isPlatformBrowser` to guard browser-only APIs like `localStorage` and DOM manipulation.

```typescript
if (isPlatformBrowser(inject(PLATFORM_ID))) { /* browser only */ }
```

---

### Q378. What is `PLATFORM_ID`?

**Answer:** Injection token identifying the runtime platform — browser or server.

```typescript
const isBrowser = isPlatformBrowser(inject(PLATFORM_ID));
```

---

### Q379. What is `DOCUMENT` token in SSR?

**Answer:** Platform-abstracted document reference safe for both browser and server contexts.

```typescript
inject(DOCUMENT).title = 'My App';
```

---

### Q380. What is unified application builder?

**Answer:** Angular 21 `@angular/build:application` merges CSR/SSR pipelines.

```json
"builder": "@angular/build:application"
```

---

### Q381. What is `outputMode: static`?

**Answer:** Builds a static client-only app without server bundle — ideal for SPAs hosted on CDN.

```json
"options": { "outputMode": "static", "ssr": false }
```

---

### Q382. What is prerendering?

**Answer:** Generates static HTML for routes at build time instead of per-request server rendering.

```bash
ng build --prerender
```

---

### Q383. What is `TransferState`?

**Answer:** Transfers server-fetched data to the client, avoiding duplicate HTTP requests during hydration.

```typescript
transferState.set(USERS_KEY, users);
```

---

### Q384. What is `makeStateKey`?

**Answer:** Creates a typed key for `TransferState` to store and retrieve serialized data.

```typescript
const USERS_KEY = makeStateKey<User[]>('users');
```

---

### Q385. What is hydration mismatch?

**Answer:** Server HTML differs from client render — common with random IDs or dates.

```typescript
// Fix: generate stable IDs or render client-only
id = signal(0);
ngOnInit() { this.id.set(this.stableIdService.next()); }
```

---

### Q386. What is incremental hydration?

**Answer:** Hydrates `@defer` blocks individually as they become visible, improving Time to Interactive.

```html
@defer (hydrate on viewport) { <comments-widget /> }
```

---

### Q387. What is `bootstrapApplication` on server?

**Answer:** Server entry point bootstraps the app with server-specific providers for SSR rendering.

```typescript
// main.server.ts
export default () => bootstrapApplication(AppComponent, serverConfig);
```

---

### Q388. What is `ServerRoute`?

**Answer:** Configures per-route render mode — server, prerender, or client — in Angular SSR.

```typescript
export const serverRoutes: ServerRoute[] = [
  { path: '**', renderMode: RenderMode.Prerender },
];
```

---

### Q389. What is `RenderMode`?

**Answer:** Enum specifying how a route is rendered: `Server`, `Prerender`, or `Client`.

```typescript
import { RenderMode } from '@angular/ssr';
{ path: 'blog/:slug', renderMode: RenderMode.Server }
```

---

### Q390. What is `CommonEngine`?

**Answer:** Low-level SSR rendering engine used by Angular Node SSR to produce HTML from a URL.

```typescript
const html = await commonEngine.render({
  bootstrap,
  documentFilePath: 'index.html',
  url: '/dashboard',
});
```

---

### Q391. What is `APP_BASE_HREF`?

**Answer:** Sets the base URL for the app when deployed to a subdirectory.

```typescript
{ provide: APP_BASE_HREF, useValue: '/app/' }
```

---

### Q392. What is build optimization in Angular 21?

**Answer:** Production builds apply minification, tree-shaking, and dead code elimination via esbuild.

```bash
ng build -c production
```

---

### Q393. What is source maps in production?

**Answer:** Disabled by default in production for security; enable only for error tracking services.

```json
"sourceMap": false
```

---

### Q394. What is `externalDependencies` in build?

**Answer:** Excludes specified Node packages from bundling for server builds.

```json
"externalDependencies": ["some-node-package"]
```

---

### Q395. What is ESM output?

**Answer:** Angular 21 application builder outputs ESM-compliant bundles by default.

```json
"outputModule": true
```

---

### Q396. What is server route config?

**Answer:** Maps routes to render modes using `provideServerRouting()` for hybrid SSR/SSG apps.

```typescript
provideServerRouting(serverRoutes)
```

---

### Q397. What is `withHttpTransferCache`?

**Answer:** Caches HTTP responses during SSR and reuses them on the client to prevent duplicate fetches.

```typescript
provideClientHydration(withHttpTransferCache({ includePostRequests: true }))
```

---

### Q398. What is SEO with SSR?

**Answer:** SSR renders meta tags and content server-side so crawlers index meaningful HTML.

```html
<title>{{ pageTitle() }}</title>
<meta name="description" [content]="description()" />
```

---

### Q399. What is edge SSR deployment?

**Answer:** Deploy Angular SSR to Node, serverless, or edge runtimes using the server bundle.

```bash
node dist/my-app/server/server.mjs
```

---

### Q400. What is Angular 21 SSR best practice?

**Answer:** Use unified builder, `provideClientHydration`, `TransferState`, platform checks, and `@defer (hydrate on ...)`.

```typescript
bootstrapApplication(AppComponent, {
  providers: [provideClientHydration(withEventReplay()), provideRouter(routes)],
});
```

---

## 12. Security & Best Practices (Q401–Q430)

### Q401. How to prevent XSS in Angular?

**Answer:** Angular sanitizes interpolation by default; avoid bypassing unless trusted.

```html
<p>{{ userInput() }}</p> <!-- auto-sanitized -->
```

---

### Q402. What is `bypassSecurityTrustHtml`?

**Answer:** Marks content trusted — use only with sanitized trusted sources.

```typescript
this.trusted = this.sanitizer.bypassSecurityTrustHtml(this.verifiedHtml);
```

---

### Q403. What is `DomSanitizer`?

**Answer:** Service that sanitizes untrusted values and provides explicit bypass methods for trusted content only.

```typescript
safeUrl = this.sanitizer.bypassSecurityTrustResourceUrl(url);
```

---

### Q404. How to handle authentication tokens?

**Answer:** Attach tokens via functional HTTP interceptors; prefer HttpOnly cookies over localStorage for sensitive tokens.

```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).getToken();
  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));
};
```

---

### Q405. What is CSRF protection?

**Answer:** Angular's `withXsrfConfiguration` reads a cookie token and sends it as a header on mutating requests.

```typescript
provideHttpClient(withXsrfConfiguration({ cookieName: 'XSRF-TOKEN', headerName: 'X-XSRF-TOKEN' }))
```

---

### Q406. What is Content Security Policy?

**Answer:** HTTP header restricting script, style, and resource origins to mitigate XSS and injection attacks.

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'" />
```

---

### Q407. What is route guard for auth?

**Answer:** Functional `CanActivateFn` guards block unauthorized navigation before route activation.

```typescript
export const authGuard: CanActivateFn = () => inject(AuthService).isAuthenticated();
```

---

### Q408. What is lazy loading for security?

**Answer:** Split admin features into lazy routes with guards.

```typescript
{ path: 'admin', canActivate: [adminGuard], loadChildren: () => import('./admin/routes') }
```

---

### Q409. What is environment variable safety?

**Answer:** Never commit secrets; use environment files and CI injection.

```typescript
export const environment = { apiKey: process.env['API_KEY'] ?? '' };
```

---

### Q410. What is `providedIn: 'root'` best practice?

**Answer:** Use root-provided singleton services for app-wide state; scope sensitive services at route or component level.

```typescript
@Injectable({ providedIn: 'root' })
export class SecureApiService {}
```

---

### Q411. What is input validation?

**Answer:** Validate all user input on the client and server using Angular validators and backend checks.

```typescript
email = new FormControl('', [Validators.required, Validators.email]);
```

---

### Q412. What is output encoding?

**Answer:** Angular templates automatically encode interpolated values as HTML text, preventing XSS.

```html
<p>{{ userComment() }}</p> <!-- encoded as text, not HTML -->
```

---

### Q413. What is secure HTTP headers?

**Answer:** Set security headers via interceptors or server config to prevent MIME sniffing and clickjacking.

```typescript
req.clone({ setHeaders: { 'X-Content-Type-Options': 'nosniff' } })
```

---

### Q414. What is role-based access?

**Answer:** Check user roles in guards or effects before rendering sensitive UI or navigating to protected routes.

```typescript
effect(() => {
  if (!this.auth.hasRole('admin')) this.router.navigate(['/denied']);
});
```

---

### Q415. What is `HttpOnly` cookies?

**Answer:** Store tokens in HttpOnly cookies (server-managed) instead of localStorage when possible.

```typescript
// Server sets: Set-Cookie: token=abc; HttpOnly; Secure; SameSite=Strict
```

---

### Q416. What is dependency audit?

**Answer:** Regularly scan npm dependencies for known vulnerabilities using `npm audit`.

```bash
npm audit
```

---

### Q417. What is strict TypeScript?

**Answer:** Enable `strict` mode in `tsconfig.json` for compile-time safety and fewer runtime errors.

```json
{ "compilerOptions": { "strict": true } }
```

---

### Q418. What is avoiding `innerHTML`?

**Answer:** Prefer interpolation over `innerHTML` unless content is sanitized; raw HTML binding is an XSS vector.

```html
<!-- Prefer -->
<p>{{ content() }}</p>
<!-- Avoid unless sanitized -->
<div [innerHTML]="unsafeHtml"></div>
```

---

### Q419. What is principle of least privilege?

**Answer:** Scope providers and permissions narrowly per route/feature.

```typescript
{ path: 'reports', providers: [ReportsService], canActivate: [reportsGuard] }
```

---

### Q420. What is secure lazy import paths?

**Answer:** Use explicit dynamic import paths for lazy routes to avoid loading unauthorized feature modules.

```typescript
loadComponent: () => import('./secure/admin.component').then(m => m.AdminComponent)
```

---

### Q421. What is `OnPush` for predictability?

**Answer:** OnPush limits change detection to explicit triggers, reducing unexpected side effects and improving security auditability.

```typescript
@Component({ changeDetection: ChangeDetectionStrategy.OnPush, template: '...' })
```

---

### Q422. What is avoiding global state leaks?

**Answer:** Scope feature state to component or route providers instead of root singletons when data is sensitive.

```typescript
@Component({ providers: [FeatureStateService] }) // scoped, not root
```

---

### Q423. What is safe `window` access?

**Answer:** Guard all `window` and `localStorage` access with `isPlatformBrowser` to prevent SSR errors and leaks.

```typescript
if (isPlatformBrowser(inject(PLATFORM_ID))) window.localStorage.getItem('k');
```

---

### Q424. What is rate limiting UI?

**Answer:** Debounce or throttle user actions client-side to prevent accidental or malicious rapid submissions.

```typescript
const lastClick = signal(0);
submit() {
  if (Date.now() - this.lastClick() < 1000) return;
  this.lastClick.set(Date.now());
}
```

---

### Q425. What is logging without secrets?

**Answer:** Never log passwords, tokens, or PII in console or error tracking services.

```typescript
console.log('Login failed for', email); // never log passwords
```

---

### Q426. What is `eslint` for Angular?

**Answer:** Angular ESLint enforces code quality, accessibility, and security lint rules across the project.

```bash
ng lint
```

---

### Q427. What is accessibility security?

**Answer:** Proper ARIA prevents UI redress and improves assistive tech support.

```html
<button aria-label="Close dialog" (click)="close()">×</button>
```

---

### Q428. What is Angular Aria (preview)?

**Answer:** Headless accessible UI primitives from Angular team for building inclusive components.

```typescript
import { Accordion } from '@angular/aria';
// Headless accessible primitives
```

---

### Q429. What is secure file upload?

**Answer:** Validate file type, size, and extension on client and server before processing uploads.

```typescript
const allowed = ['image/png', 'image/jpeg'];
if (!allowed.includes(file.type)) throw new Error('Invalid file');
```

---

### Q430. What is Angular 21 security checklist?

**Answer:** Sanitize output, guard routes, use interceptors, strict TS, audit deps, zoneless-safe patterns, HttpOnly tokens.

```typescript
providers: [
  provideHttpClient(withInterceptors([authInterceptor])),
  provideRouter(routes, withEnabledBlockingInitialNavigation()),
]
```

---

## 13. Angular 21 Features (Q431–Q470)

### Q431. What is new in Angular 21?

**Answer:** Zoneless default, Vitest default, Signal Forms, HttpClient auto-provided, Angular Aria, and MCP server support.

```bash
ng new my-app
# Angular 21 — zoneless, Vitest, standalone by default
```

---

### Q432. Zoneless by default?

**Answer:** New Angular 21 projects omit Zone.js and use signal-based change detection out of the box.

```typescript
// New Angular 21 app — no zone.js import needed
bootstrapApplication(AppComponent, { providers: [provideRouter(routes)] });
```

---

### Q433. How to keep Zone.js in existing apps?

**Answer:** Import `zone.js` and explicitly provide `provideZoneChangeDetection()` during migration.

```typescript
import 'zone.js';
providers: [provideZoneChangeDetection()]
```

---

### Q434. What is Signal Forms?

**Answer:** Signals-native form API with schema-based validation and `[formField]` template binding.

```typescript
import { form, FormField, required } from '@angular/forms/signals';

login = form(signal({ email: '', password: '' }), s => {
  required(s.email);
  required(s.password);
});
```

```html
<input [formField]="login.email" />
```

---

### Q435. What is `[formField]` rename?

**Answer:** Angular 21.1 renamed experimental `[field]` to `[formField]`.

```html
<input [formField]="profile.name" />
```

---

### Q436. What is `compatForm`?

**Answer:** Bridges existing reactive `FormGroup` instances to Signal Forms for incremental migration.

```typescript
import { compatForm } from '@angular/forms/signals/compat';
const signalForm = compatForm(existingFormGroup);
```

---

### Q437. Vitest as default runner?

**Answer:** New projects use `@angular/build:unit-test` with Vitest instead of Karma/Jasmine.

```json
"test": { "builder": "@angular/build:unit-test" }
```

---

### Q438. HttpClient auto-provided?

**Answer:** Importing `HttpClient` is sufficient; `provideHttpClient()` is only needed for interceptors or custom config.

```typescript
// No provideHttpClient() needed for basic usage
export class Api { private http = inject(HttpClient); }
```

---

### Q439. When to call `provideHttpClient`?

**Answer:** Call it when adding interceptors, fetch backend, XSRF config, or JSONP support.

```typescript
provideHttpClient(withInterceptors([logInterceptor]))
```

---

### Q440. What is Angular MCP server?

**Answer:** Model Context Protocol server giving AI tools project context like routes, components, and config.

```bash
ng mcp
```

---

### Q441. What is Angular Aria?

**Answer:** Developer-preview headless accessible UI primitives.

```typescript
import { Menu, MenuItem } from '@angular/aria';
```

---

### Q442. What is regex in templates?

**Answer:** Angular 21 allows regex literals directly in template expressions for pattern matching.

```html
@if (email().match(/^[^@]+@[^@]+\.[^@]+$/)) { <span>Valid</span> }
```

---

### Q443. What is `@defer` viewport options?

**Answer:** Configure `rootMargin` and other IntersectionObserver options on the viewport trigger.

```html
@defer (on viewport({ rootMargin: '100px' })) { <widget /> }
```

---

### Q444. What is `hydrate on` trigger?

**Answer:** Defers hydration of a block until a specified condition, improving SSR Time to Interactive.

```html
@defer (hydrate on idle) { <footer-widget /> }
```

---

### Q445. What is unified application builder?

**Answer:** Single `@angular/build:application` builder handles CSR, SSR, and prerendering pipelines.

```json
"builder": "@angular/build:application"
```

---

### Q446. What is Node.js requirement?

**Answer:** Angular 21 requires Node.js v22.12+ or v24.0+.

```bash
node -v  # v22.12+ or v24.0+
```

---

### Q447. What is TypeScript 5.9 requirement?

**Answer:** Angular 21 requires TypeScript 5.9 or later for full language feature support.

```json
"typescript": "~5.9.0"
```

---

### Q448. What is `ng update` to v21?

**Answer:** Official CLI command to migrate dependencies and apply schematics to Angular 21.

```bash
ng update @angular/core@21 @angular/cli@21
```

---

### Q449. What is Karma removal impact?

**Answer:** Karma is no longer default; migrate to Vitest.

```bash
ng generate @angular/core:karma-to-vitest
```

---

### Q450. What is `provideBrowserGlobalErrorListeners`?

**Answer:** Registers global `error` and `unhandledrejection` listeners for centralized error reporting.

```typescript
providers: [provideBrowserGlobalErrorListeners()]
```

---

### Q451. What is `resource()` in Angular 21?

**Answer:** Generic async data primitive exposing `value`, `status`, and `error` signals.

```typescript
posts = resource({ loader: () => fetch('/api/posts').then(r => r.json()) });
```

---

### Q452. What is `linkedSignal` use case?

**Answer:** Derives a writable signal from source signals with custom computation logic.

```typescript
filter = signal('all');
filtered = linkedSignal({
  source: () => ({ items: this.items(), f: this.filter() }),
  computation: s => s.items.filter(i => s.f === 'all' || i.type === s.f),
});
```

---

### Q453. What is `input.required`?

**Answer:** Declares a mandatory component input; Angular errors if the parent omits it.

```typescript
id = input.required<string>();
```

---

### Q454. What is `model()` two-way binding?

**Answer:** Writable signal input enabling `[(model)]` parent-child synchronization.

```html
<app-editor [(content)]="articleBody" />
```

---

### Q455. What is `viewChild.required`?

**Answer:** Signal query that throws if the queried element is not found in the view.

```typescript
dialog = viewChild.required<ElementRef>('dialog');
```

---

### Q456. What is `contentChild` signal?

**Answer:** Signal-based query for projected content, replacing `@ContentChild` decorator.

```typescript
header = contentChild(HeaderComponent);
```

---

### Q457. What is `withComponentInputBinding`?

**Answer:** Router feature mapping route params and data directly to component `input()` signals.

```typescript
provideRouter(routes, withComponentInputBinding())
```

---

### Q458. What is `withViewTransitions`?

**Answer:** Enables native browser View Transitions API for animated route changes.

```typescript
provideRouter(routes, withViewTransitions())
```

---

### Q459. What is `provideHttpClientTesting` only?

**Answer:** In tests, provide both `provideHttpClient()` and `provideHttpClientTesting()` for mock HTTP.

```typescript
TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting()] });
```

---

### Q460. What is `@let` in templates?

**Answer:** Declares a local template variable from an expression, avoiding repeated signal calls.

```html
@let total = price() * qty();
<p>Total: {{ total }}</p>
```

---

### Q461. What is `@for` empty block?

**Answer:** Renders fallback content when the iterated collection is empty.

```html
@for (item of items(); track item.id) { <li>{{ item.name }}</li> }
@empty { <li>No items</li> }
```

---

### Q462. What is `provideEnvironmentInitializer`?

**Answer:** Runs initialization logic when an environment injector is created, per lazy feature.

```typescript
provideEnvironmentInitializer(() => inject(Telemetry).init())
```

---

### Q463. What is `afterNextRender` SSR safety?

**Answer:** Defers browser-only initialization until after the first client render, safe for SSR.

```typescript
afterNextRender(() => this.initBrowserOnlyLib());
```

---

### Q464. What is signal-first component pattern?

**Answer:** Use signals for all component state, inputs, and derived values instead of class properties.

```typescript
@Component({ template: `@if (user()) { <h1>{{ user()!.name }}</h1> }` })
export class Profile { user = input<User | null>(null); }
```

---

### Q465. What is deprecated `*ngIf` migration?

**Answer:** Use the control-flow migration schematic to convert `*ngIf`/`*ngFor` to `@if`/`@for`.

```bash
ng generate @angular/core:control-flow
```

---

### Q466. What is `bootstrapApplication` with SSR hydration?

**Answer:** Combine `bootstrapApplication` with `provideClientHydration` for full SSR + hydration support.

```typescript
providers: [provideClientHydration(withEventReplay())]
```

---

### Q467. What is PrimeNG/Material zoneless compatibility?

**Answer:** Ensure UI libraries support zoneless/event binding; may need updated versions or unstyled mode.

```typescript
// Verify library version supports zoneless before removing zone.js
import { provideZonelessChangeDetection } from '@angular/core';
```

---

### Q468. What is `outputMode` hybrid?

**Answer:** Server output mode with SSR enabled for dynamic routes and prerendering for static routes.

```json
"ssr": true, "outputMode": "server"
```

---

### Q469. What is `ng mcp` for AI agents?

**Answer:** Starts an MCP server exposing project structure, routes, and diagnostics to AI coding tools.

```bash
ng mcp
# Exposes component tree, routes, config to MCP clients
```

---

### Q470. What is the Angular 21 recommended stack?

**Answer:** Standalone + signals + zoneless + OnPush + `@if/@for` + Vitest + application builder + functional guards/interceptors.

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `@for (u of users(); track u.id) { <app-user [user]="u" /> }`,
})
export class UserList {
  private api = inject(UserApi);
  users = toSignal(this.api.getAll(), { initialValue: [] });
}
```

---

## 14. Architecture & Advanced Patterns (Q471–Q500)

### Q471. What is standalone-first architecture?

**Answer:** Bootstrap with `bootstrapApplication`, lazy-load standalone components, and avoid NgModules for new features.

```typescript
bootstrapApplication(AppComponent, { providers: [provideRouter(routes)] });
```

---

### Q472. What is feature folder structure?

**Answer:** Organize code by feature domain with co-located components, services, and routes.

```text
src/app/features/users/
  user-list.component.ts
  user.service.ts
  user.routes.ts
```

---

### Q473. What is smart/dumb component pattern?

**Answer:** Smart components manage state and data; dumb (presentational) components receive `input()` and emit `output()`.

```typescript
// Dumb
@Component({ selector: 'app-price', template: '{{ value() | currency }}' })
export class Price { value = input(0); }

// Smart
@Component({ template: `<app-price [value]="product().price" />` })
export class ProductPage { product = signal<Product>({ price: 99 }); }
```

---

### Q474. What is facade pattern?

**Answer:** A facade service simplifies complex subsystem interactions behind a single API for components.

```typescript
@Injectable({ providedIn: 'root' })
export class UsersFacade {
  private api = inject(UserApi);
  private store = inject(UserStore);
  load() { this.api.getAll().subscribe(u => this.store.setUsers(u)); }
}
```

---

### Q475. What is repository pattern?

**Answer:** Encapsulates data access logic behind a repository interface, decoupling components from HTTP details.

```typescript
@Injectable({ providedIn: 'root' })
export class UserRepository {
  private http = inject(HttpClient);
  findAll() { return this.http.get<User[]>('/api/users'); }
}
```

---

### Q476. What is barrel export?

**Answer:** An `index.ts` re-exports public API from a feature folder for cleaner imports.

```typescript
// users/index.ts
export * from './user.service';
export * from './user-list.component';
```

---

### Q477. What is monorepo with libraries?

**Answer:** Share code across apps via Angular libraries generated with `ng generate library`.

```bash
ng generate library @myorg/shared-ui
```

---

### Q478. What is micro-frontend with Angular?

**Answer:** Use module federation or web components/Angular Elements.

```typescript
const el = createCustomElement(WidgetComponent, { injector });
customElements.define('mf-widget', el);
```

---

### Q479. What is custom provider token pattern?

**Answer:** Define `InjectionToken` interfaces for pluggable, testable dependencies.

```typescript
export const LOGGER = new InjectionToken<Logger>('LOGGER');
providers: [{ provide: LOGGER, useClass: ConsoleLogger }]
```

---

### Q480. What is functional interceptor chain?

**Answer:** Compose multiple `HttpInterceptorFn` functions in order via `withInterceptors`.

```typescript
provideHttpClient(withInterceptors([authInterceptor, retryInterceptor, logInterceptor]))
```

---

### Q481. What is route-level providers?

**Answer:** Scope services to a route subtree by adding `providers` on the route config.

```typescript
{ path: 'checkout', providers: [CheckoutService], loadComponent: () => import('./checkout') }
```

---

### Q482. What is guard composition?

**Answer:** Chain multiple functional guards on a route; all must pass for activation.

```typescript
{ path: 'admin', canActivate: [authGuard, adminGuard], loadComponent: () => import('./admin') }
```

---

### Q483. What is dynamic form architecture?

**Answer:** Build forms at runtime from schema metadata using signals and computed form structures.

```typescript
const schema = signal<FieldSchema[]>([]);
form = computed(() => buildFormFromSchema(this.schema()));
```

---

### Q484. What is state colocation?

**Answer:** Keep state close to the feature that owns it.

```typescript
@Component({ providers: [WizardStore], template: '...' })
```

---

### Q485. What is global vs local state decision?

**Answer:** Global for auth/theme; local for forms/wizards.

```typescript
@Injectable({ providedIn: 'root' }) export class AuthStore {}
@Component({ providers: [StepperStore] }) export class Stepper {}
```

---

### Q486. What is event-driven communication?

**Answer:** Use a typed event bus service for loose coupling between unrelated features.

```typescript
@Injectable({ providedIn: 'root' })
export class EventBus {
  private events = new Subject<AppEvent>();
  emit(e: AppEvent) { this.events.next(e); }
  on$ = this.events.asObservable();
}
```

---

### Q487. What is `ControlValueAccessor` for design systems?

**Answer:** Integrate custom design system inputs with Angular forms via `NG_VALUE_ACCESSOR`.

```typescript
@Component({
  selector: 'ds-input',
  providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: DsInput, multi: true }],
})
export class DsInput implements ControlValueAccessor {}
```

---

### Q488. What is renderless logic with directives?

**Answer:** Encapsulate DOM behavior in directives without creating extra component wrappers.

```typescript
@Directive({ selector: '[appInfiniteScroll]' })
export class InfiniteScrollDirective { /* logic only */ }
```

---

### Q489. What is plugin architecture with DI?

**Answer:** Register multiple plugin implementations via multi-providers for extensible apps.

```typescript
{ provide: PLUGINS, useClass: AnalyticsPlugin, multi: true }
{ provide: PLUGINS, useClass: ErrorPlugin, multi: true }
```

---

### Q490. What is abstraction over HttpClient?

**Answer:** Define an abstract API client interface so features depend on contracts, not HTTP directly.

```typescript
@Injectable({ providedIn: 'root' })
export abstract class ApiClient {
  abstract get<T>(url: string): Observable<T>;
}
```

---

### Q491. What is error boundary pattern?

**Answer:** Wrap feature sections in an error-catching component that displays fallback UI on failure.

```typescript
@Component({ template: `@if (error()) { <app-error [error]="error()" /> } @else { <ng-content /> }` })
export class ErrorBoundary { error = signal<Error | null>(null); }
```

---

### Q492. What is i18n architecture?

**Answer:** Mark translatable strings with `i18n` attributes and extract messages for translation files.

```bash
ng extract-i18n
```

```html
<h1 i18n="@@homeTitle">Welcome</h1>
```

---

### Q493. What is theming architecture?

**Answer:** Centralize theme state in a signal-based service and apply CSS variables or data attributes.

```typescript
@Injectable({ providedIn: 'root' })
export class ThemeService {
  theme = signal<'light' | 'dark'>('light');
  apply() { document.body.dataset['theme'] = this.theme(); }
}
```

---

### Q494. What is performance budget?

**Answer:** Set bundle size limits in `angular.json` to fail builds that exceed performance thresholds.

```json
"budgets": [{ "type": "initial", "maximumWarning": "500kb", "maximumError": "1mb" }]
```

---

### Q495. What is CI pipeline for Angular 21?

**Answer:** Run lint, Vitest tests, and production build in CI on every pull request.

```bash
npm ci && ng lint && ng test --no-watch && ng build --configuration production
```

---

### Q496. What is Nx with Angular?

**Answer:** Nx monorepo tooling provides caching, affected testing, and library boundaries for large Angular workspaces.

```bash
npx create-nx-workspace@latest --preset=angular
```

---

### Q497. What is domain-driven folder structure?

**Answer:** Organize by business domain rather than technical layer for better scalability.

```text
src/app/domains/billing/
src/app/domains/inventory/
src/app/shared/ui/
```

---

### Q498. What is API layer separation?

**Answer:** Split data-access, feature, and UI layers within each domain for clear responsibility boundaries.

```text
data-access/ (services, models)
feature/     (smart components, routes)
ui/          (presentational components)
```

---

### Q499. What is incremental migration to Angular 21?

**Answer:** Update dependencies, convert to standalone, migrate control flow, and switch to Vitest step by step.

```bash
ng update @angular/core@21 @angular/cli@21
ng generate @angular/core:standalone
ng generate @angular/core:control-flow
ng generate @angular/core:karma-to-vitest
```

---

### Q500. What is the complete Angular 21 interview summary?

**Answer:** Master standalone components, signals (`signal`, `computed`, `effect`, `input`, `output`, `model`), zoneless change detection, built-in control flow (`@if`, `@for`, `@switch`, `@let`, `@defer`), Signal Forms, Vitest testing, SSR/hydration, functional guards/interceptors, HttpClient (auto-provided), and the unified application builder.

```typescript
// Angular 21 — modern production pattern
@Component({
  selector: 'app-root',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [RouterOutlet, UserListComponent],
  template: `
    <header>{{ title() }}</header>
    <main>
      @if (isAuthenticated()) {
        <app-user-list />
      } @else {
        <p>Please log in</p>
      }
    </main>
    <router-outlet />
  `,
})
export class AppComponent {
  title = signal('Angular 21 App');
  private auth = inject(AuthService);
  isAuthenticated = computed(() => this.auth.user() !== null);
}
```

---

## Quick Reference

| Topic | Angular 21 Default |
|-------|-------------------|
| Bootstrap | `bootstrapApplication()` |
| Components | Standalone |
| Change Detection | Zoneless |
| State | Signals-first |
| Control Flow | `@if`, `@for`, `@switch` |
| Forms | Reactive + Signal Forms (experimental) |
| HTTP | `HttpClient` auto-provided |
| Testing | Vitest |
| Build | `@angular/build:application` |
| Node.js | v22.12+ / v24.0+ |
| TypeScript | 5.9+ |

---

**Author note:** This guide covers **500 questions** from basic to advanced for **Angular 21**. Practice each snippet in a local project with `ng new my-app` to reinforce concepts.
