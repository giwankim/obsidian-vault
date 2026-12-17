---
title: "Rewriting Shopify’s Storefront Renderer in Rust (2026)"
source: "https://shopify.engineering/rust"
author:
  - "[[Logan Martel]]"
published: 2001-12-08
created: 2026-12-09
description: "How we took a fleet of AI agents from 20 passing specs to 80 billion requests a day."
tags:
  - "clippings"
---

> [!summary]
> Shopify describes rewriting its Storefront Renderer from Ruby to Rust in about 90 days with a fleet of AI agents, finishing before Black Friday. A closed-loop "software factory" verified every change against a shared JSON spec contract of the Ruby renderer's behavior, while a data-oriented architecture with declared inputs, rebuilt circuit breakers and admission control, and production mirroring provided the rest of the confidence. The Rust renderer now serves tens of billions of daily requests at half the CPU and half the median response time, and handled about 350 billion requests over Black Friday and Cyber Monday without an incident.

*Each dot marks a doubling of the specs (saved examples of Ruby’s behavior) that the Rust renderer passes: eight of the ten fell in the first month.*

How do you rapidly rewrite a battle-tested system serving [5.5% of all websites](https://w3techs.com/technologies/details/cm-shopify "W3Techs: Shopify usage statistics and market share") (and [more than 14% of US ecommerce](https://shopifyinvestors.gcs-web.com/static-files/592d11b1-1ed1-41a4-b03b-eb400154509a "Shopify investor presentation: US ecommerce market share")), and build enough confidence to replace it fully ahead of its highest traffic season?

This summer, a small group of Shopify engineers set an ambitious goal: rebuild the web application behind millions of online storefronts in time for Black Friday.

Rust is now serving tens of billions of daily requests and smoothly running our largest flash sales in production at half the CPU utilization and half the median response time, with pages loading up to 3x faster for several of our largest merchants.

*Each pair compares Ruby and Rust: a shorter bar is better.*

Twenty years of [Liquid-powered](https://www.shopify.com/ca/partners/blog/115244038-an-overview-of-liquid-shopifys-templating-language "Shopify Partners: An overview of Liquid, Shopify’s templating language") themes and billions of daily requests depend on Shopify’s Storefront Renderer, and we saw an opportunity for large performance gains if the rewrite landed ahead of our merchants’ most important weekend. The challenge was getting there confidently.

Even with a fleet of AI agents, rewriting millions of lines of Ruby in 90 days is no task for blind chance. Every change needed fast, automatic verification that the new renderer matched the vetted behavior of the old one, and assurances that it would scale. So we built the **closed-loop software factory** first.

*A fleet of agents worked together to concurrently implement known spec requirements while continually discovering new ones.*

By Black Friday, we had merged nearly 20,000 pull requests, averaging 1.4 million lines changed per week.

This post covers how we safely rewrote a large and dynamic **multi-tenant web application**: the loop that verified every change, the architecture our agents built on, and our battle-testing against production traffic.

## Why rewrite?

We had nearly run out of ways to make the Ruby renderer faster. Earlier this year, months of runtime improvements and out-of-band garbage-collector tuning had successfully cut fleetwide latency by more than 20 percent, but the returns were flattening out. The Ruby renderer was once its own hefty migration, carved out of our Rails monolith by hand over multiple years [dating back to 2019](https://shopify.engineering/how-shopify-reduced-storefront-response-times-rewrite "Shopify engineering blog: Reducing storefront response times with a rewrite"), deployed globally, and subject to extensive performance optimization efforts. Liquid, the template language that every theme is written in, runs on a virtual machine, and that VM was already Rust inside the Ruby process, with roots dating to [liquid-c](https://github.com/Shopify/liquid-c/tree/8412f0b52f483932a972d17785c337e802700388 "Shopify GitHub: Liquid C extension source at the referenced revision") in 2014.

However, each value that a template read from a shop object still meant a call from Rust into Ruby across a [foreign function interface](https://en.wikipedia.org/wiki/Foreign_function_interface "Wikipedia: Foreign function interfaces between programming languages"), the boundary between the two runtimes. The rest of the request lifecycle, nearly half of CPU time, stayed inside Ruby’s object model and lock contention. That cost was spread so thin across call sites that no single smoking-gun optimization remained. The VM was effectively trapped like a fast car stuck between stop signs.

*In the Rust renderer, the same reads stay inside one runtime.*

Why couldn’t Ruby’s JIT make those stops cheap? [YJIT](https://shopify.engineering/ruby-yjit-is-production-ready "Shopify engineering blog: Ruby YJIT is production-ready") had made the rest of our Ruby faster, but it compiles Ruby code, specializing on the types it sees, and here the caller wasn’t Ruby. A call from the native VM entered Ruby through the C API as a generic dispatch. YJIT could compile the methods on the far side, but the crossing itself was C code it couldn’t touch.

More threads were no help either, since Ruby’s **global VM lock**, like Python’s GIL, lets only one thread run Ruby at a time. Furthermore, over a third of remaining request time was spent waiting for data, and our split-brain Ruby/Rust runtime was poorly suited for concurrent IO. Porting one more piece to native code would only have moved the boundary, so we were left with rewriting the whole renderer to achieve a unified architecture.

*Unlike many AI-assisted Rust rewrites of single-user runtimes, ours meant migrating a globally distributed and multi-tenant application sharing live databases, caches, carts, shopper sessions, and merchant themes packed with two decades of quirks.*

## Parity: the complexity of replacing Storefront

[Textbook advice](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/ "Joel on Software: Things you should never do, part I") says never to rewrite a working system from scratch, and a brand new renderer ordinarily means a big-bang cutover. We kept ours incremental by applying the [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html "Martin Fowler: The Strangler Fig application migration pattern") pattern at the routing layer ([Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/advanced/dynamic_modules "Envoy documentation: Dynamic modules")). Both renderers ran side by side behind it while routing rules moved whole requests, path by path and shop by shop, in steps we could undo. Any buyer could be served by either renderer, so both had to return the same page.

Though they may seem highly-cacheable, storefront pages are incredibly dynamic. Page personalization includes the buyer’s market and language, who is signed in and which products are available to them, what’s in their cart, their currency at the live exchange rate, whether they’re a human or shopping agent, and many additional inputs.

The same codebase that renders Liquid pages serves about 140 endpoints in all, including the GraphQL Storefront API, endpoints available to Themes over JS, Search APIs, the [Universal Commerce Protocol](https://ucp.dev/ "Universal Commerce Protocol: An open standard for agentic commerce") for agents, and numerous other features. Liquid itself has been in production at Shopify since 2006 and we still support any page untouched from that era.

Five layers interact in rendering any Liquid page: more than 300 domain-specific Shopify objects, filters and tags, the merchant’s theme, the shop’s data and settings, the dynamic request, and of course raw Liquid semantics itself. In the theme layer alone, Shopify’s flagship theme [Horizon](https://github.com/Shopify/horizon "Shopify GitHub: Horizon theme source") has 555 drop-down settings in the Admin.

*Horizon’s 555 drop-downs alone, at about three options each, allow more combinations than the observable universe has atoms, and a merchant can pick any other theme from the Theme Store or write their own.*

Twenty years of themes also bring [**Hyrum’s Law**](https://www.hyrumslaw.com/ "Hyrum’s Law: How users depend on observable system behavior") to bear: with enough users, every observable behavior, here every possible byte of the HTML, is one that somebody depends on, whether the docs declare it or not. This may include even commonly misunderstood behaviors, like `{% if a and b or c %}` being read right to left, as `a and (b or c)`, or `{% if cart.item_count %}` passing on an empty cart since only `nil` and `false` count as false.

*Twenty years of themes depend on many arbitrary quirks of Liquid behavior.*

What, then, do you check a rewritten application against? Had we attempted to design a specification in advance, it would have described the renderer we *believed* we had, rather than behavior as it existed in the real world. So we knew that `correctness` would mean rendering **the same bytes as the Ruby renderer** for the same request against the same state.

We already had checks for parts of this. Extensive prior effort had [specified open-source Liquid](https://github.com/Shopify/liquid-spec "Shopify GitHub: Liquid conformance specification and tests") through conformance tests, with [fuzzing](https://github.com/Shopify/liquid-spec/blob/84bf25e0edbca5f7e530574788b0f875ab331f50/lib/liquid/spec/adversarial.rb#L425 "Shopify GitHub: Liquid adversarial fuzzing tests at the referenced assertion") to reach interpreter inputs that no test named. A service we call the Verifier also [checked Storefront Renderer deployments](https://shopify.engineering/how-shopify-reduced-storefront-response-times-rewrite "Shopify engineering blog: Reducing storefront response times with a rewrite") by replaying shadowed requests out-of-band, but we had no fast local verification loop covering all five layers involved in rendering themes.

In fact, we had already tried a slower loop through the Verifier alone: on each turn, we generated code, deployed it, replayed recorded requests, and analyzed the HTML that differed. Every guess cost us a deploy of more than 40 minutes. The diffs that each run brought back never sorted themselves by cause, so we had to cluster a spiderweb of HTML diffs into grouped root causes for LLMs to further investigate. We also still had most of our 140 endpoints to cover.

*Running the Verifier is a slow loop. We needed one that could run locally.*

### The specs: a shared JSON contract for rendering Storefronts

The last weeks of the summer went to the part that would judge the renderer: a format for local-first specs, a runner for them, and the first saved examples. Each spec is a language-agnostic, declarative JSON description of an end-to-end request and its response. A spec runs against a fixed **baseline** of database rows, and carries only the rows it adds or changes as a patch.

The spec below began as a Ruby test about money, in which a buyer in Sweden opens a product page (`?country=SE`) on a shop that sells in Canadian dollars.

*Trimmed from 10 recorded headers and 11 checks: a field the runner doesn’t know fails the load, so a misspelled check can’t be silently skipped.*

The specs take the form of [Given-When-Then](https://martinfowler.com/bliki/GivenWhenThen.html "Martin Fowler: Given-When-Then behavior specifications") to specify behaviors by example. *Given* the rows in the spec’s patch, *when* its `steps` send the request, *then* each of its `checks` must hold on the response.

In this example, three of the attached rows set the price that the checks expect: the variant costs 100.00 Canadian dollars, the rate to kronor is 7.0, and the shop adds a 2% conversion fee. Multiplied out, 100.00 × 7.0 × 1.02 comes to 714.00, which a Swedish buyer reads as `714,00 SEK`. A spec can also list `effects`: what the request must do besides answering. Here the side effect is a small timing metric. Many other specs test tracking events, expected log lines, outbound service calls, and writes to the cache and the database.

Our first task was to import a large volume of Ruby’s existing integration tests into this shared format. For each behavior that those tests named, we also folded in the assertions on state and side effects from its related white-box tests, which check the same behavior from the inside. We parsed the syntax tree of every test with [Prism](https://github.com/ruby/prism "Ruby GitHub: Prism parser"), Ruby’s own parser, and turned each assertion into a check with auditable provenance. We then ran each test against an unchanged Ruby renderer to record its full request and state requirements. Agents helped reduce related tests to the smallest patched state that kept their coverage. About half of our library was imported from these tests.

*Each check keeps the Ruby file and line of its assertion, and the same JSON file can judge Ruby, Rust, or any implementation behind an adapter.*

For every spec file, our build pipeline generates a Rust test that installs the spec’s rows in a local database and sends the request through the same service layers as production. A guess that had cost us a deploy of more than 40 minutes could now be checked on a laptop, against a spec that runs in a fraction of a second. The runner treats each known failure the way pytest treats a [**strict expected failure**](https://docs.pytest.org/en/stable/how-to/skipping.html "pytest documentation: Skipping and expected failures"). A spec that the Rust renderer can’t pass yet carries a `known_failure` mark, and a marked spec that starts to pass fails the run. The mark therefore has to come off in the same change that makes the spec pass, and the spec holds like a ratchet thereafter.

*The excerpt is a pagination spec imported from a Ruby test.*

At the start of week 1, all we had in Rust was the skeleton to load data and render basic JSON, and our Black Friday goal was twelve weeks out. On the first day of that week, the Rust renderer passed its first 20 specs.

### The factory: a fleet of agents shipping the rewrite

Given a backlog of known failing specs, our agents could quickly proceed to implement missing requirements. A spec like the Swedish buyer’s entered the queue marked as a known failure. An agent would write the missing behavior until the spec passed locally, remove its `known_failure` mark, and open a pull request that had to clear every spec and check. A second agent on a different model reviewed the change before the merge queue landed it on main.

At first, a single loop did both the finding and the fixing, so an agent that found a missing spec had to stop and resolve it. We split discovery into its own lane. That lane ran through the Verifier, the [**differential testing**](https://en.wikipedia.org/wiki/Differential_testing "Wikipedia: Differential testing") pipeline we had tried before. We ran it on deployed builds of the Rust renderer and leaned on agents to gather and distill the differences it found into our shared spec format. We kept only the candidates that passed locally in Ruby and failed in Rust. The other half of our library arrived this way. The two lanes fed each other, and together they are what we call our **closed-loop software factory**.

*One lane resolves failing specs while the other discovers new ones from differences between the two renderers.*

The loop already provided the work and judged every change. With many agents working at once, each only needed to know what the others had in hand. In week 3 we gave them a plain **message board**, shared across machines, which we named Usenet after the newsgroups it was modeled on. A task was a post that named the specs it would close and the paths it expected to change. Before it edited anything, an agent read the board and checked which live tasks touched the same paths. An agent in the middle of a task never went back to fetch new posts, so we had its runtime deliver them into the session. A claim on a task was a lease that lapsed unless its agent kept posting. A post only informed: it locked no file and blocked no merge.

*When an agent takes a task, the board prints the closest tasks already claimed, and a claim stays alive only while its agent keeps posting.*

The specs could also be green on a change that was still wrong. Our agents would often re-implement small Ruby routines that a shared module already owned. One such change needed a file’s extension and split the name at a dot. Ruby’s own routine skips leading dots, so to Ruby the name `..png` has no extension. To the new code, it had one. A spec would catch the difference only if someone had saved an example with a name like that.

So every change also had to clear a **code checker**. It runs deterministic lints over each diff and puts a list of yes-or-no questions to [a small classifier model](https://typesafe.ai/blog/introducing-system-one-models-and-jev "Typesafe: System One classifier models and Jev"). One question asks whether the change re-implements a Ruby routine that the shared module already owns, and a “yes” blocks the merge unless its author records a reason. That finding blocks because a warning is read once and forgotten. The checker asks each question a second time with the code’s comments removed, so that a comment can’t argue the verdict. We announced the checker in week 4. By the end of week 5, it was a required check.

Human engineering attention gradually shifted toward improving those guardrails, owning tradeoffs on the riskiest changes, and deciding the architecture, infrastructure, and resiliency of the application. By week 5, we were merging hundreds of pull requests daily and, despite a merge queue, the median pull request would successfully merge within about an hour after it was opened.

A check, however, runs only after the code is written. The architecture our agents built on could stop some mistakes earlier, so it was part of the factory too: a [**pit of success**](https://blog.codinghorror.com/falling-into-the-pit-of-success/ "Coding Horror: Falling into the pit of success") for them to fall into, built so that the easiest way to add a Liquid object, an endpoint, or a database read would also be the correct one.

*Each pull request has to clear these gates in turn. The checker’s part runs in seconds: its model answers one yes-or-no question in about half a second.*

## LiquidVM: Liquid and its objects in one runtime

A Liquid object, such as `product` or `cart`, is how a template reads a shop’s data. In the Ruby renderer, nearly all of these objects still lived on the Ruby side of the boundary. We had tried moving them into Rust one at a time, and the returns were small and kept shrinking. The rewrite moved every one of them behind one **trait**: a contract that a type must fulfill before the compiler accepts it. Every object lived in Rust behind that trait, so reading `product.title` was now simply a single state lookup within the VM.

To add an object such as `product`, an agent writes its property reads, its equality, and whatever else differs, and the trait’s defaults answer the rest, like truthiness, blank checks, and iteration. A default can also hide an omission: an object that left out its Ruby class’s integer conversion would convert silently to 0. The guide that our agents work from therefore makes every object port that conversion or declare it undefined.

A theme arrives exactly as its merchant wrote it, so before the VM runs a template, an optimizing compiler rewrites it. The Rust renderer inherited that compiler from the VM that already ran inside the Ruby renderer. We lower each parsed template straight to [**static single assignment**](https://en.wikipedia.org/wiki/Static_single-assignment_form "Wikipedia: Static single-assignment form") form, a graph of basic blocks in which every value is assigned exactly once, and six optimization passes rewrite that graph. Consider a loop where the `if` condition never holds, and every iteration reads one title.

```
{% for product in products %}
  {% if 3 > 5 %}SALE {% endif %}
  <li>{{ product.title | downcase }}</li>
{% endfor %}
```

*Four of the compiler’s six passes at work on the loop above: constant folding decides `3 > 5` at compile time, two more passes remove what is left of the branch, and loop vectorization batches the title lookup.*

One of those passes, **loop vectorization**, batches work across a loop’s iterations. When a loop looks up an image by handle for each product, a plain loop would make one read per product, the classic **N+1**. For lookups by handle such as that one, the VM hands the loop’s lookups to the data loader as one batch, the layer that fetches a page’s data, with no change to the theme’s Liquid.

## Data-oriented request architecture

### Request flow

A VM that never left Rust still needed a request around it. Our first request path in Rust handed facts about a request, such as which shop the request is for, from layer to layer in a bag of untyped values. Nothing in the compiler tied the layer that set a value to the layers that read it, so a layer could ask for the shop before any layer had resolved it, and we would learn of it only at run time.

We replaced the bag with typed stages. By data-oriented we mean that a request is plain data that moves one way through those stages, and that each endpoint receives only the inputs it declares. The stages work in the manner of [**parse, don’t validate**](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/ "Alexis King: Parse, don’t validate"): each stage is a type that carries what it established, so code that needs the shop must ask for a request whose shop is already known. Code that asks for the shop before a stage has resolved it now fails to compile.

*Each stage hands the request on as a stricter type, and bookkeeping runs after the last byte by default, so a buyer doesn’t wait on a write or a log line.*

The inputs are declared in the same spirit: each endpoint names the inputs it needs as a struct and receives nothing else. It has no raw HTTP request to reach into. The Swedish buyer’s country is one such input, since it changes the price. In Ruby, with one shared request object, an endpoint could read any header, so the inputs that decided whether a rendered page could be reused were listed by hand, and nothing reported an input that the list had missed. In Rust, the struct *is* that list, and an endpoint can’t read an input that it hasn’t declared.

### IO and data loading

An agent’s change could await two independent reads one after the other, pass every spec, and still add a round trip to the page. A page finds out what data it needs only as its template runs, one read at a time, and the Ruby renderer had batched those reads by hand at each call site and only one layer deep: a read made inside another read’s callback was not batched.

In Rust, database reads leave the renderer through one **IO client**, which batches under every call site, akin to [**GraphQL’s approach**](https://github.com/graphql/dataloader "GraphQL GitHub: DataLoader for batching and caching data requests"). The first read opens a batch and yields to the scheduler once. Every other read that the same request sends to the same database’s replicas during that yield joins the batch, and the batch goes out as a multi-statement call. The client can only batch reads that are in flight together.

*Six statements asked for in one scheduler turn go out as one batch on two connections, two round trips in place of six, and the client never mixes two requests in one call.*

A page is assembled from sections that know nothing of each other, so ten sections that need the same product ask for it ten times. The **data loader** holds each answer for the length of the request, so the product is read once.

A render left to itself pays for its reads in sequence, since it runs on one thread and awaits each read inline. The loader therefore records the loads a page needed as a **plan**. On the next request for that kind of page, it starts those loads beside the render, so the waits overlap and the reads can batch.

*The render never waits for a plan, and a wrong plan wastes work without changing a page.*

Two independent reads can't share a batch if the code waits for the first to finish before starting the second, so a rule in the code checker blocks that pattern. Many specs also assert the count of IO round trips to prevent unexpected regressions.

## Scale and resiliency: rebuilding the safety that came free with Ruby’s workers

While our agents closed the parity gap spec by spec, we worked in parallel on infrastructure, scale, and resiliency so that the new renderer would hold under a flash sale. No spec held the rules for that: they had come free with Ruby’s workers.

*Infrastructure work took off in the week that parity work peaked.*

Each Kubernetes pod of the Ruby renderer runs many worker processes, the **pre-fork** model, and each worker renders one page at a time. A busy worker can’t take a second request, a count of busy workers says how much room is left, and an oversized worker can be recycled alone. Our Rust renderer is one multi-threaded process per Kubernetes pod serving many requests at once, so none of the rules tuned to a worker still held.

### Circuit breakers: a binomial test in place of a window tracker

Copying [**circuit breaker**](https://martinfowler.com/bliki/CircuitBreaker.html "Martin Fowler: The circuit breaker resiliency pattern") rules from Ruby quickly proved ineffective on Rust. A breaker stops sending requests to a dependency that keeps failing. Every Ruby worker keeps one for each database shard, through [Semian](https://github.com/Shopify/semian "Shopify GitHub: Semian resiliency library"), our open-source resiliency library, and opens it after a fixed count of errors. Our first Rust breaker copied that rule as a count of errors in a window. A fixed count, however, is a different share of traffic at every volume, and one Rust process carries the traffic of many Ruby workers. Take a made-up rule of 3 errors in 10 seconds. At 2 requests a second, 3 errors are 15% of the requests in that window, and at 300 a second they are 0.1%.

*A breaker guards each database shard from inside the process. One process can’t recycle a part of itself, so a memory watchdog (the small mark at its entrance) takes the whole Kubernetes pod out of rotation before memory runs out.*

That made the copied count wrong in two ways. At one process’s volume it was too sensitive: replayed traffic showed us requests that Ruby had answered and Rust had failed, and they led us to the breaker. A few slow renders, each failing several reads at once, could reach that count by themselves. A higher count would have been too blunt: a real failure spread thinly across many processes stays under the count in every one of them.

We needed a rule about the share of failures, at any volume. We replaced the count on each shard’s reads with an exact one-sided [**binomial test**](https://en.wikipedia.org/wiki/Binomial_test "Wikipedia: The binomial statistical test"), which asks how surprising the recent failures would be on a healthy shard. The breaker opens when the *k* failures among its *n* most recent requests would be improbable, at confidence *γ*, if the shard’s true failure share sat at or under a ceiling *c*:

∑<sub>i=k</sub><sup>n</sup> binom(n, i) c<sup>i</sup> (1 − c)<sup>n − i</sup> ≤ 1 − γ

At an illustrative 10% ceiling and 99.9% confidence, the breaker opens at 6 failures in 10 requests and at 131 in 1,000. A busy shard therefore opens its breaker close to the ceiling, and a quiet one only after a large share of its requests fail. Before it gated a request, we ran the new rule in **shadow mode** beside the old one in production, recording only what it would have done.

*Each database shard has one breaker, shared by every request in the process. Once open, it lets a single probe through at each interval.*

The breaker protected a failing shard from our process. The process also needed protection from its own traffic.

### Admission Control: per-shop concurrency limits and a pressure signal for the autoscaler

In a saturation test, a cache connection pool ran dry before the CPU did. Ruby’s worker count had been our concurrency limit all along. The number of workers had capped how many renders could ask for a connection at once, and one process serving many requests has no such cap.

So each Rust process gets a fixed number of execution slots behind a short queue. A render that finds the slots busy waits, and one that finds the queue full is refused quickly with a [**load shedding**](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/ "Amazon Builders’ Library: Using load shedding to avoid overload") 503. Each shop may hold at most a fixed share of those slots and queue places, so one shop’s flash sale leaves slots for its neighbors.

For a time, each shard also had a [bulkhead](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead "Microsoft Azure Architecture Center: The bulkhead pattern") in the shape of Ruby’s, a fixed number of tickets for its reads. The tickets held a busy, healthy shard back as hard as a slow one, so we replaced them with a bounded connection pool, where a wait that times out counts toward the shard’s breaker.

So what should the autoscaler read? It needed a number that keeps rising after a process is full. CPU reads low while requests wait on IO, and slot occupancy stops at 100%. Each process therefore reports its **pressure** once a second: how much work it was asked to do, as a multiple of what it can do. A process with every slot busy and three renders arriving for each one it admits reports 3.

*Occupancy stops at full, while the requests turned away by admission still count toward pressure.*

`pressure = max(CPU, (λ · S) / C)`

Here *λ* is the rate at which renders arrive, *S* the mean time one holds a slot, and *C* the number of slots, so the second term is the share of the slots that the arriving work would fill: queueing theory’s [offered load](https://en.wikipedia.org/wiki/Offered_load "Wikipedia: Offered load in queueing theory") per slot. The process doesn’t need to time a render to measure it. [Little’s law](https://en.wikipedia.org/wiki/Little%27s_law "Wikipedia: Little’s law in queueing theory") gives *S* as its busy slots divided by its admission rate, which leaves two ratios that the process already counts:

`(λ · S) / C = (busy slots / C) × (arrivals / admissions)`

While every arrival is admitted, the second ratio is 1 and the term is plain occupancy. Once arrivals are refused, they keep growing while admissions can’t, and the term grows with them, which is how a full process comes to report 3. The autoscaler resizes each pool of Kubernetes pods on the pool’s average pressure.

### Mirroring and simulation: battle-testing infra under production bursts

No spec had shown us a wrong breaker rule or a missing concurrency limit. We looked for gaps like those with load tests and with **request mirroring** in Envoy. With mirroring, Ruby answered the buyer as usual while the routing layer fired copies of read-only requests at Rust. The first copies went out in week 5, four weeks before the first shops moved.

*A mirroring rule only names where a copy goes, so a bad rule can only add or drop a copy, and every rule expires on its own.*

Early runs named the shops whose requests they would copy. Our first run without that filter failed many of its copies, and the logs blamed circuit breakers open on the database. The logs named the wrong cause. Those copies had been sent to a region that could not read their shop’s data, so their reads failed at the network. A retry wrapper had then replaced the network error with a “circuit open” error, and that was the error we logged. We fixed the error reporting, and a copy now goes to its shop’s own region or isn’t sent.

In all, more than 50 million mirrored requests showed us gaps that we would otherwise have missed. On a refused connection, Ruby failed the request at once while Rust held it through a run of blind retries, so we removed those retries. These gaps were fixed before most shops moved.

[Load tests](https://speakerdeck.com/martelogan/a-commerce-centric-take-on-queueing-fairly-at-high-throughput?slide=111 "Logan Martel on Speaker Deck: Queueing fairly at high throughput, load test slide") began in week 7 and our first company-wide scale test ran in week 8, both before the first shops moved. For rarer failures we built a **fault-injection** suite, checked [TLA+](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf "Amazon engineering paper: Formal methods and TLA+") models of our key concurrent designs across up to nine million states, and ran a [Game Day](https://shopify.engineering/four-steps-creating-effective-game-day-tests "Shopify engineering blog: Four steps to creating effective Game Day tests") of recovery protocols with our SREs.

### The ramp: every traffic move as a routing rule

Every traffic move was a rule that we published to the routing layer’s **control plane** without a deploy. Each rule matched requests by route, set of shops, and share of buyer sessions. Withdrawing the rule undid the move. We had exercised that routing and its kill switches with a Ruby process standing in for Rust, so the means to stop a move existed before anything had moved.

*A share is settled by a hash of the buyer’s session, to pin users to a given renderer.*

We began in week 9 with a [**canary release**](https://martinfowler.com/bliki/CanaryRelease.html "Martin Fowler: Canary releases") of the first shops, then shares of sessions. The condition on every step was [rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/ "Amazon Builders’ Library: Ensuring rollback safety during deployments"). Since the two renderers shared carts and sessions, a buyer moved back to Ruby kept both.

Gradually, we began moving larger cohorts of key shops until it became clear that going all-in on Rust was the safest move: a single system to manage rather than multiple modes side by side. In week 11, during our second company-wide scale test, we failed Rust’s traffic over to Ruby and back on purpose. In week 12, with that rehearsal behind us, our largest shops moved. Most of the traffic had moved before Black Friday week began.

## Black Friday week: our largest flash sales and performance

On Black Friday, our merchants sold [$7.6 billion](https://www.shopifyholidayretail.com/insights/global "Shopify holiday retail insights: Global Black Friday sales") in a single day, with sales peaking at $6.8 million per minute. Across Black Friday and Cyber Monday, they sold [$18.1 billion](https://shopify.engineering/bfcm-war-room "Shopify engineering blog: Inside Shopify’s BFCM war room (2026)") to more than 94 million shoppers. Black Friday weekend was the goal we had set in the summer, and the Rust renderer went into it with more than 34,000 passing specs and more than a billion live comparisons against Ruby behind it, serving over 60 billion requests a day. On Black Friday, it served 80 billion. That weekend, Rust crossed a million requests a second for the first time.

In the opening minute of one of the season’s largest flash sales, a single shop’s traffic to the Rust renderer spiked to 49x what it had been ten minutes earlier, and Rust handled the burst for millions of requests without batting an eye. Its median response time in that minute was 18 milliseconds.

*Requests the Rust renderer completed each minute for one shop, as a multiple of the level ten minutes before the sale opened.*

On server efficiency, storefront pages now rendered in **less than half the CPU** and about half the memory on Rust compared to Ruby. The median server response time fell by 48%, and on pages rendered fresh, the 90th percentile fell by about 40%.

Finally, the stop signs were gone: LiquidVM’s reads were unified in a single runtime without a garbage collector or Ruby interpreter at play. Speedups reached real buyers at every step of a page load, and several of our largest merchants saw speedups up to 3x faster on browser [FCP](https://web.dev/articles/fcp "Google web.dev: First Contentful Paint") and [LCP](https://web.dev/articles/lcp "Google web.dev: Largest Contentful Paint").

<video controls="controls" title="Ruby and Rust storefront page-load comparison"><source src="https://cdn.shopify.com/videos/c/o/v/9f01612ac97341f6ac0ea2c329b85e31.mp4" type="video/mp4"></video>

*Sample storefront pages in a phone-sized browser: each side plays its median of five loads.*

## Closing the loop: the three mechanisms we leaned on

When is a rewrite tested enough to run at scale? [Coverage alone isn’t strongly correlated](https://www.cs.ubc.ca/~rtholmes/papers/icse_2014_inozemtseva.pdf "Inozemtseva and Holmes: Coverage is not strongly correlated with test suite effectiveness") with how well a suite finds faults, so we asked how each kind of defect could ship and which instrument would stop it. Each instrument had a role in our rewrite, formal methods like TLA+ among them, but we leaned primarily on three mechanisms to land the rewrite swiftly and confidently: our **spec framework**, our **architecture**, and **production battle-testing**.

*Eight ways a defect ships and the instrument that stops each one, with the three we leaned on marked.*

Our spec framework provided a fast local loop for parity checks: it could tell an agent, in under a second, that a page was wrong. A test-mined and production-fed backlog of failing specs provided a constant queue of work for our agents, and ensured that we never regressed as development continued. Since the Swedish buyer’s spec first passed, every change has had to produce `714,00 SEK` again. Comparisons against production traffic surfaced the requirements that ported tests had missed, akin to what Anthropic’s engineers independently found in [migrating their Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust "Anthropic engineering: Migrating the Messages API to Rust").

Our architecture provided a pit of success. It closed off a kind of change that could pass every spec and still be wrong: an endpoint that reads an input it has not declared fails to compile, before any spec or check runs.

When it was time to scale the system, our source of truth became simulation and shadowing from production. Mirrored requests and synthetic load showed us what no spec or type had: an error log that named the wrong cause, and a connection pool that ran dry before the CPU did. Eventually, the final ramp was a footnote relative to what we had already tested at scale.

Twelve weeks after its first 20 specs passed, the Rust renderer came through Black Friday and Cyber Monday, about 350 billion requests in five days, without a single incident. It is now the largest buyer-facing application at Shopify, and its scope will continue to expand.

## Acknowledgements

This rewrite was the work of many people. Marco Rudilosso, Ian Ker-Seymer, Dominic Petrick, Guillaume Malette, and Logan Martel saw it through from inception to conclusion. Félix Descôteaux, Justin Reid, Fletcher Dares, and Samuel Williams also each owned key infrastructure in getting us ready for BFCM weekend. On the management side, Philip Tolton and Mathieu Perreault supported the project throughout. Many others contributed along the way.

Thank you to each of them, to the teams that helped scale our infrastructure, to the SREs who ran the scale tests and the Game Day with us, and to everyone whose hard work on the original Ruby renderer set the standard that this one had to match.
