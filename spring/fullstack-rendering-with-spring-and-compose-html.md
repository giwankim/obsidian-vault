---
title: Fullstack rendering with Spring and Compose HTML
source: https://spring.io/blog/2026/12/08/fullstack-rendering-with-spring-and-compose-html
author:
published:
created: 2026-12-10
description:
tags:
  - clippings
---

> [!summary]
> Sébastien Deleuze introduces spring-compose-html, an experimental Spring integration for the Compose HTML Early Access Preview that renders typed `@Composable` Kotlin functions as HTML on the server with Spring MVC or WebFlux. Pages can optionally hydrate only their interactive islands in the browser via Kotlin/Wasm or Kotlin/JS, and the rest of the application can stay in Java. He positions it as a type-safe, injection-resistant alternative to Thymeleaf, FreeMarker, or JMustache that renders roughly 5x to 10x more pages per second, with possible inclusion in Spring Framework once Compose HTML is stable.

## Fullstack rendering with Spring and Compose HTML

In the last few months, I have been exploring a new way to render web pages in Spring applications with [Compose HTML](https://github.com/JetBrains/compose-multiplatform/tree/master/html/eap) in collaboration with JetBrains, who recently shared their side of the story in the [Exploring Compose HTML for Server-Side Rendering](https://blog.jetbrains.com/kotlin/2026/08/exploring-compose-html-for-server-side-rendering/) blog post. Today, I am happy to share [spring-compose-html](https://github.com/sdeleuze/spring-compose-html), an experimental Spring integration for the Compose HTML Early Access Preview.

It renders typed `@Composable` functions as HTML pages on the server side with Spring MVC (or Spring WebFlux), with optional client-side [hydration](https://en.wikipedia.org/wiki/Hydration_\(web_development\)) with [Kotlin/Wasm which is now stable](https://kotlinlang.org/docs/whatsnew25.html#kotlin-wasm-is-stable) or Kotlin/JS. Components are written in Kotlin, but the rest of your application can be written in Java, as shown [below](#usage-from-java).

![Spring Compose HTML](https://static.spring.io/blog/sdeleuze/20261109/spring-compose-html.png)

The server renders the whole page (1), the browser displays it immediately (2), and only the interactive islands are hydrated (3).

## Why Compose HTML?

- **One language from server to browser**: the same typed components can be rendered on the server and, when needed, made interactive in the browser, without a separate frontend project. Rendering pages on the server and hydrating only the interactive parts shares some principles with the [Astro Islands architecture](https://docs.astro.build/en/concepts/islands/) or [Next.js Server-Side Rendering](https://nextjs.org/docs/pages/building-your-application/rendering/server-side-rendering).
- **Type-safe and secure**: pages are regular Kotlin functions compiled at build time, with no template parsed or expression language evaluated at runtime, which makes Compose HTML immune by design to the server-side template injection vulnerabilities that have regularly affected template engines. Components only receive typed parameters, so errors like a misspelled property are caught at compile time, and text and attribute values are HTML-escaped by default.
- **Fast**: since there is no template to interpret, Compose HTML renders roughly 5x to 10x more pages per second than Thymeleaf or JMustache, as shown in the [performance](#performance) section below.
- **Proven**: it reuses the declarative programming model and runtime that millions of Android developers rely on to build mobile UIs with [Jetpack Compose](https://developer.android.com/compose), applied to HTML and CSS.

For Spring developers, it is an alternative to traditional templating engines like [Thymeleaf](https://www.thymeleaf.org/), [FreeMarker](https://freemarker.apache.org/index.html) or [JMustache](https://github.com/samskivert/jmustache), to fullstack UI frameworks like [Vaadin](https://vaadin.com/), and for many websites, a simpler alternative to the combination of REST endpoints with a React or Angular frontend: one project, one language, and interactivity only where needed.

## How does it work?

Compose is made of layers: a Kotlin compiler plugin and a runtime, which track state and update the UI efficiently, and UI component libraries on top. Jetpack Compose and Compose Multiplatform provide mobile and desktop components like `Column`, `Row` or Material widgets, drawn by Compose itself. Compose HTML keeps the same compiler plugin and runtime, but swaps those components for HTML elements and CSS: you write `Div`, `Button` or `Form`, which map directly to the HTML sent to the browser, so existing web skills still apply.

## Server-side rendering

The simplest use case is a regular Spring controller rendering a page. A `composeDocument` function returning a `ComposeHtmlView` is provided for either Spring MVC or Spring WebFlux. It renders a complete HTML document, doctype included, described with Kotlin code using typed parameters: no view names, no template files, no `Map` model. Styles are typed too, declared in a `StyleSheet`:

```kotlin
@Controller
class TodoController(private val repository: TodoRepository) {

    @GetMapping("/")
    fun page(): ComposeHtmlView {
        val todos = repository.findAll()
        return composeDocument {
            Html(attrs = { lang("en") }) {
                Head {
                    Title { Text("Todos") }
                    Style(TodoStyles)
                }
                Body {
                    H1 { Text("Todos (${todos.size})") }
                    Ul(attrs = { classes(TodoStyles.list) }) {
                        todos.forEach { todo -> Li { Text(todo.title) } }
                    }
                }
            }
        }
    }
}

object TodoStyles : StyleSheet() {
    val list by style {
        padding(0.px)
        color(Color("#2f6f5e"))
    }
}
```

Parts of the page can be extracted into regular `@Composable` functions with typed parameters to be reused across pages, and user actions can be handled with plain HTML forms posted to controllers. The result is plain server-rendered HTML, without any JavaScript or Wasm involved.

Existing HTML and CSS, like a design mockup or pages from a legacy application, can be converted to Compose HTML with coding agents. Since Compose HTML is statically typed, it is a great fit for them: the compiler catches their mistakes, giving them fast and precise feedback.

## Usage from Java

In a Java project, Compose HTML can be used as a pure view rendering technology, like Thymeleaf or JMustache would be. Composable functions and lambdas can only be written in Kotlin, but the rest of the Spring application (controllers, services, repositories, tests) stays in Java. Java and Kotlin sources live side by side in the same Gradle module with the Kotlin JVM and Compose compiler plugins applied, Java sources in `src/main/java` and Kotlin sources in `src/main/kotlin`.

The Kotlin side exposes a regular function returning a Spring MVC `View`, with a `@file:JvmName` annotation to give it a Java-friendly class name:

```kotlin
@file:JvmName("TodoPage")

fun todoView(todos: List<Todo>): View = composeDocument {
    Html(attrs = { lang("en") }) {
        Head {
            Title { Text("Todos") }
            Style(TodoStyles)
        }
        Body {
            H1 { Text("Todos (${todos.size})") }
            Ul(attrs = { classes(TodoStyles.list) }) {
                todos.forEach { todo -> Li { Text(todo.title) } }
            }
        }
    }
}
```

The Java controller calls it with the typed parameters of the page:

```java
@Controller
public class TodoController {

    private final TodoRepository repository;

    public TodoController(TodoRepository repository) {
        this.repository = repository;
    }

    @GetMapping("/")
    public View page() {
        return TodoPage.todoView(this.repository.findAll());
    }
}
```

See the [`ssr-todo-java`](https://github.com/sdeleuze/spring-compose-html/tree/main/examples/ssr-todo-java) example for a complete Java application.

## Optional client-side hydration

When some parts of the page need to be interactive, the related components can be shared between the server and the browser: the server renders them as HTML, and the browser hydrates them to make them interactive.

The project is typically split in three Gradle modules:

- `shared`: Kotlin Multiplatform library with `jvm` and `wasmJs` targets, the Compose compiler plugin and the `androidx.compose.runtime:runtime`, `org.jetbrains.compose.html.eap:html-core-eap` and `org.jetbrains.compose.html:kotlinx-browser-common-subset` dependencies, containing the components.
- `server`: Spring Boot application depending on `shared` and `spring-compose-html-webmvc` (or `-webflux`), serving the frontend bundle as static resources.
- `frontend`: Kotlin/Wasm browser application depending on `shared`, whose `main()` calls `hydrateRoot`, packaged as a JavaScript bundle with `wasmJsBrowserDistribution`.

### Shared components

Shared components are written once in the `shared` Kotlin Multiplatform module, compiled for both the JVM and Wasm, and can leverage state and event handlers:

```kotlin
@Composable
fun Counter(initialCount: Int, onCountChange: (Int) -> Unit = {}) {
    var count by remember(initialCount) { mutableStateOf(initialCount) }

    Div(attrs = { classes(CounterStyles.card) }) {
        Output { Text("$count") }
        Button(attrs = {
            type(ButtonType.Button)
            onClick {
                count++
                onCountChange(count)
            }
        }) { Text("Increment") }
    }
}

object CounterStyles : StyleSheet() {
    val card by style {
        display(DisplayStyle.Flex)
        gap(24.px)
        padding(48.px)
    }
}
```

The UI is a function of the state. `mutableStateOf` creates a value observed by Compose, and `remember` keeps it across executions. When `count++` runs, the runtime re-executes only the composable functions reading `count` (a "recomposition") and updates only the DOM nodes that changed: no manual DOM manipulation, no diffing of the whole page. On the server, the same function runs once to produce HTML. In the browser, it keeps running and reacts to state changes.

### Initial server-side rendering

The initial rendering of the page, including the shared components, is performed on the server, so the browser displays the content right away without waiting for any JavaScript or Wasm. Wrapping a shared component in a `HydrationRoot` marks it as an island to hydrate later in the browser: it renders the component HTML along with its public initial state, serialized here with `Int::toString`. The page also loads the browser entry point:

```kotlin
@Controller
class CounterController {

    @GetMapping("/")
    fun page(@RequestParam count: Int?) = composeDocument {
        Html(attrs = { lang("en") }) {
            Head {
                Title { Text("Counter") }
                Style(CounterStyles)
            }
            Body {
                H1 { Text("Counter") }
                HydrationRoot(count ?: 0, Int::toString, hydrationId = "counter") {
                    Counter(it)
                }
                Script(attrs = { type(ScriptType.Module); src("/counter.js") })
            }
        }
    }
}
```

### Making islands interactive

The browser entry point, compiled to Kotlin/Wasm (or Kotlin/JS), hydrates the island with `hydrateRoot` using the same component: it deserializes the initial state and reuses the server-rendered DOM, attaching the event handlers instead of rendering it again. The rest of the page stays static HTML:

```kotlin
fun main() {
    hydrateRoot(String::toInt, hydrationId = "counter") {
        Counter(it) { count -> window.history.replaceState(null, "", "?count=$count") }
    }
}
```

### Live updates

Hydrated islands can also react to data pushed by the server, not only to user interactions. The [`sse-events`](https://github.com/sdeleuze/spring-compose-html/tree/main/examples/sse-events) example renders an activity feed on the server, then adds new events at the top as the server publishes them with [server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events) (a Spring MVC `SseEmitter`).

In the browser, the Kotlin/Wasm entry point hydrates the feed with the server-rendered events, then a `LiveFeed` composable wrapping the shared `Feed` component adds each received event to a mutable state list, which recomposes the feed:

```kotlin
fun main() {
    hydrateRoot(FeedEvent::deserializeAll, hydrationId = "feed") { LiveFeed(it) }
}

@Composable
fun LiveFeed(initialEvents: List<FeedEvent>) {
    val events = remember { initialEvents.toMutableStateList() }
    var live by remember { mutableStateOf(false) }

    DisposableEffect(Unit) {
        // Only receive the events published after the latest one rendered on the server
        val eventSource = EventSource("/events?after=${initialEvents.firstOrNull()?.id ?: 0}")
        eventSource.onopen = { live = true }
        eventSource.onerror = { live = false }
        eventSource.onmessage = { message ->
            events.add(0, FeedEvent.deserialize(message.data.toString()))
        }
        onDispose { eventSource.close() }
    }

    Feed(events, live)
}
```

Since composable functions can be re-executed at any recomposition, side effects like opening a connection are not performed directly in their body. `DisposableEffect` runs its block once when the island enters the composition, here at hydration, and runs its `onDispose` cleanup block, which closes the connection, when the island leaves it.

`EventSource` is a typed Kotlin binding for the browser API, from [kotlinx-browser](https://github.com/Kotlin/kotlinx-browser), which covers most DOM and browser APIs (`fetch`, `WebSocket`, `localStorage`, etc.) for Kotlin/Wasm and Kotlin/JS. Shared components, also compiled for the JVM, use the `kotlinx-browser-common-subset` provided by Compose HTML instead, with placeholder implementations on the JVM.

The `FeedEvent` class is defined once in the `shared` module, and used both by the server to publish events and by the browser to read them. This is a big advantage of using the same language on both sides: no cross-language bindings, like TypeScript types generated from an OpenAPI schema, to generate and keep in sync with the server code.

## Data points

These data points were measured with Compose HTML `0.0.2+dev8`.

### Performance

The benchmark measures with [JMH](https://github.com/openjdk/jmh) the rendering throughput of the todo application page listing 10 todos, with `spring-compose-html-webmvc`, against Thymeleaf 3.1.5 and JMustache 1.16 variants.

![Rendering throughput](https://static.spring.io/blog/sdeleuze/20261109/benchmark.svg)

Compose HTML renders roughly 5x to 10x more pages per second than the templating engine variants, depending on whether the lowering plugin is applied.

### Static assets size

For the hydration islands example, the JS/Wasm assets transferred for the first page are approximately 176 KB with Gzip enabled, then they are cached (same assets for all pages for now). Approximately 86% is infrastructure (Compose, Kotlin stdlib) and 14% is specific to this website. Pages without islands ship no JavaScript or Wasm at all.

The breakdown by package of the Wasm code size (function bodies only) is the following (generated with Binaryen argument `-g`):

![Wasm code size breakdown](https://static.spring.io/blog/sdeleuze/20261109/wasm-analysis.svg)

Reducing the size is theoretically possible, but would require some work on the toolchain and library.

## Build

### Dependencies

The libraries are not published yet, so you need to clone the [repository](https://github.com/sdeleuze/spring-compose-html) and install them in your local Maven repository with:

```shell
./gradlew publishToMavenLocal
```

Then add the dependency matching your web stack:

- `org.springframework.experimental:spring-compose-html-webmvc` for Spring MVC
- `org.springframework.experimental:spring-compose-html-webflux` for Spring WebFlux

The Compose runtime comes from the Google Maven repository, and the Compose HTML EAP artifacts from the JetBrains development repository:

```kotlin
repositories {
    mavenCentral()
    google()
    maven("https://packages.jetbrains.team/maven/p/cmp/dev")
    mavenLocal()
}

dependencies {
    implementation("org.springframework.experimental:spring-compose-html-webmvc:0.1.0-SNAPSHOT")
}
```

### Plugins

The Compose compiler plugin must be applied to the application (alongside the Kotlin JVM or Multiplatform plugin), and the Compose HTML lowering plugin can optionally be applied for faster rendering (see the [performance](#performance) data points above):

```kotlin
plugins {
    id("org.jetbrains.kotlin.plugin.compose") version "2.4.21"
    // Optional, lowers static parts at compile time for faster rendering
    id("org.jetbrains.compose.html.lowering") version "0.0.2+dev8"
}
```

Like the Compose HTML EAP artifacts, the lowering plugin comes from the JetBrains development repository, to declare in `settings.gradle.kts`:

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven("https://packages.jetbrains.team/maven/p/cmp/dev")
    }
}
```

### Hot reload

Spring Boot devtools restarts the application when classes on its classpath change, and Gradle continuous build recompiles them when sources change. Combined, they allow you to see your component updates after a simple browser reload, with `spring-boot-devtools` added as a `developmentOnly` dependency.

For a single module application, run `./gradlew bootRun` in one terminal and `./gradlew -t classes` in another one.

With hydration, the `server` module needs some customization to use the `shared` module classes directories instead of its JAR, otherwise devtools won't detect updates. First, enable the classes variant of Kotlin modules for the JVM target in `gradle.properties`:

```markdown
kotlin.jvm.addClassesVariant=true
```

Then, in the `server` module `build.gradle.kts`, customize the `bootRun` classpath to resolve the `shared` module from the compilation classpath (classes directories) and the other dependencies from the runtime classpath:

```kotlin
tasks.bootRun {
    val isShared = { id: ComponentIdentifier ->
        id is ProjectComponentIdentifier && id.projectPath == ":shared"
    }
    classpath = sourceSets.main.get().output +
        configurations.compileClasspath.get().incoming.artifactView { componentFilter(isShared) }.files +
        configurations.runtimeClasspath.get().incoming.artifactView { componentFilter { !isShared(it) } }.files
}
```

Assuming the `server` module `processResources` task copies the `frontend` bundle into its static resources like in the [hydration-counter](https://github.com/sdeleuze/spring-compose-html/blob/main/examples/hydration-counter/server/build.gradle.kts) example, start the application with:

```shell
./gradlew :server:bootRun
```

And run the continuous build in another terminal:

```shell
./gradlew -t :shared:compileKotlinJvm :server:processResources
```

When a component is updated, devtools restarts the server with the new `shared` classes, and the updated frontend bundle is served after a browser reload.

## What's next?

Our goal is to define what a great server-side rendering and hydration experience with Spring and Compose HTML should look like. spring-compose-html is experimental and built on top of an Early Access Preview, so APIs will evolve, and we will consider it for [inclusion in Spring Framework](https://github.com/spring-projects/spring-framework/issues/37664) once Compose HTML is released as a stable module of the [compose-multiplatform](https://github.com/JetBrains/compose-multiplatform/) project.

Please give it a try with the [examples](https://github.com/sdeleuze/spring-compose-html/tree/main/examples) and share your feedback on [the related Spring Framework issue](https://github.com/spring-projects/spring-framework/issues/37664) or in the [spring-compose-html](https://github.com/sdeleuze/spring-compose-html/issues) issue tracker.

![](https://spring.io/img/extra/footer.svg)

## Get ahead

VMware offers training and certification to turbo-charge your progress.

[Learn more](https://spring.academy/)

## Get support

TrueSource Spring Enterprise offers support and binaries for OpenJDK™, Spring, and Apache Tomcat® in one simple subscription.

[Learn more](https://spring.io/support)

## Upcoming events

Check out all the upcoming events in the Spring community.

[View all](https://spring.io/events)
