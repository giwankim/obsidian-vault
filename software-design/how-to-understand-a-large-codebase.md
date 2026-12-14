---
title: "How to Understand a Large Codebase"
source: "https://donraab.medium.com/how-to-understand-a-large-codebase-e03e6c7619eb?sk=ad7117bfed2803ee30e5211f43669b5b"
author:
  - "[[Donald Raab]]"
published: 2026-12-13
created: 2026-12-13
description: "More"
tags:
  - "clippings"
---

> [!summary]
> Donald Raab argues that large codebases become understandable through information chunking and mind maps, using Eclipse Collections as the example. He describes method categories, a Smalltalk feature simulated in Java with `Category` annotations, which group the many methods on types like `RichIterable` and can generate Mermaid/PlantUML mind maps and categorized class-level JavaDoc. He closes by suggesting such categorization matters more as developers must understand AI-generated code without reading it line by line.

[Eclipse Collections](https://github.com/eclipse-collections/eclipse-collections) uses annotated methods to support method categories.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*C0gOdwISDhkY0uR67BfccQ.jpeg)

You can tell the “Eclipse Collections Categorically” book by its cover. The icons are method categories.

## Mind the Map

One approach to understanding a large codebase is to use strategies like information chunking paired with visualizations like mind maps to make it possible to see the forest (architecture/design) for the trees (source code). Information [chunking](https://en.wikipedia.org/wiki/Chunking_\(psychology\)) allows us to break complex things into smaller chunks. In the case of large classes, it is helpful to organize methods into categories following the simple guideline.

> [The human mind can comprehend seven plus or minus two things at a time.](https://donraab.medium.com/simplicity-0ab7f5d4cf7f?source=friends_link&sk=b814c169d202010854bcf745ab725992)

Mind maps are a great strategy for communicating different aspects of a large codebase, including package hierarchies, class hierarchies, and feature-rich APIs. If you read my blogs regularly, you may have seen the mind map of the `RichIterable` API I shared in a blog titled “[Visualizing Eclipse Collections](https://medium.com/oracledevs/visualizing-eclipse-collections-646dad9533a9?source=friends_link&sk=3370a5e8bb5a516e6b5d7040f7d0955b)” in 2018.

The following mind map was hand drawn in this blog to break the large number of methods in the RichIterable API into various categories. Each category is broken into chunks where necessary to keep each level under nine elements.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*0OM2yeFvMAZCEu8O2S4WBQ.png)

Mind map of methods on `RichIterable` type

The thought process I had for this blog would wind up becoming the subconscious strategy for organizing my book “Eclipse Collections Categorically.” I had yet to make the leap to simulating method categories in Java code, but that would happen while I was writing the book.

## Bind the Book

The book, “[Eclipse Collections Categorically](https://sensiblesymmetry.com/)”, was first published in March 2025. There was a mind map with method categories hidden in plain sight on the cover. The orange annotations in the image at the top of this blog are not actually part of the cover. They are the names of the method categories that each icon represents. Below is what the cover looks like in full color.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*tcYVrCRt6-WWDP3VrNp_ZA.png)

The cover of “Eclipse Collections Categorically” book was designed by [Sara Raab](https://www.linkedin.com/in/sara-raab-78ba9a81/)

The book will empower you with strategies for structuring code bases so they are easy to read and learn.

> **You can get a free Kindle copy of “Eclipse Collections Categorically” on December 16, 2026 on Amazon. Search fo the title and “$0.00 to buy” for the Kindle version in your regional Amazon web site.**

## Map the Methods, Categorically

We have been working on augmenting the Eclipse Collections API with `Category` [annotations](https://github.com/eclipse-collections/eclipse-collections/tree/master/eclipse-collections-api/src/main/java/org/eclipse/collections/api/annotation/category) for all of the methods on the interfaces in the API jar. This will take a little time, and we are working on three interfaces at a time to keep pull requests small and easy to review. As we add the annotations, we are also augmenting the JavaDoc to make it much more useful both in web version and in the IDE.

We are no longer adding Custom Code Folding Regions so that IntelliJ can organize our APIs for us.

> **IntelliJ, Eclipse, NetBeans and VS Code should provide the ability to group methods by annotations in their respective method structure views.**

The following blog is what I shared with the Java community about method categories and Custom Code Folding Regions before I published my book.

## [Grouping Java methods using custom code folding regions with IntelliJ](https://donraab.medium.com/grouping-java-methods-using-custom-code-folding-regions-with-intellij-bdff0b4fb2a3?source=post_page-----e03e6c7619eb------------------------------------------&sk=b1a6a0af0450bebb471c6c1b73ea07f3)

### Simulating the lost Smalltalk feature of method categories in Java IDEs.

donraab.medium.com

I included some text about Custom Code Folding Regions in the book to show what is possible. See the following excerpt from Chapter 2 of “Eclipse Collections Categorically.”

![](https://miro.medium.com/v2/resize:fit:2000/format:webp/1*4v0Bnq5pNBKfeOtiiwKSBA.png)

How Custom Code Folding Regions enhanced exploring Eclipse Collections RichIterable type in the IntelliJ

The effect of the custom code folding regions is on the bottom right of the page, moving from one big pile of methods, to a set of methods grouped in the IDE in a tree view by method category.

To zoom in on what this looks like in IntelliJ in `RichIterable`, have a look here.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*eUwTuvh8xmn5CM6LsgHQpw.png)

Custom Code Folding Regions made this possible in IntelliJ with no changes

If IntelliJ adds support for grouping methods in the Structure View by Annotation, the manual text regions in source become completely unnecessary, and we will remove them from the source code of `RichIterable`.

## See the Sailboat

Eclipse Collections is not the only library that can benefit from method categories. You can use the same approach to help organize your own application and library code bases. The mind map visualizations you can create using AI tooling are incredible. I would demonstrate the possibilities here, but I’m not marketing any particular AI tools. If you want to see what is possible, ask your favorite AI tool to create a mind map that can browse full source for `RichIterable`, and do it on a single page with no scrolling.

I will show you what you can create programmatically once you have the method category annotations applied to your types. The following code can create a plantuml mind map of all the methods in `RichIterable`. Once the methods (detail) are grouped by their method categories, we can see the sailboat via the categories (design).

```c
@Test
public void plantumlMindMap()
{
    CategoryIndex categoryIndex = CategoryIndex.fromClass(RichIterable.class);
    MutableSortedSetMultimap<MethodCategory, String> mindmapIndex =
            categoryIndex.categoryMethods()
                    .collectKeyMultiValues(
                            Functions.identity(),
                            Method::getName,
                            Multimaps.mutable.sortedSet.of(
                                    Comparator.<String>naturalOrder()));

    String startMindMap = """
            [plantuml, richiterable-mindmap, svg]
            @startmindmap
            """;

    StringBuilder builder = new StringBuilder();
    mindmapIndex.forEachKeyMultiValues(
            (c, r) -> {
                builder.append("* " + c.toString() + "\n");
                r.forEach(m -> builder.append("** " + m + "\n"));
            });

    String endMindMap = """
            @endmindmap""";

    String mindmap = startMindMap + builder.toString() + endMindMap;
    System.out.println(mindmap);

    assertEquals("""
            [plantuml, richiterable-mindmap, svg]
            @startmindmap
            * Converting 🔌
            ** appendString
            ** into
            ** makeString
            ** toArray
            ** toBag
            ** toBiMap
            ** toImmutableBag
            ** toImmutableBiMap
            ** toImmutableList
            ** toImmutableMap
            ** toImmutableSet
            ** toImmutableSortedBag
            ** toImmutableSortedBagBy
            ** toImmutableSortedList
            ** toImmutableSortedListBy
            ** toImmutableSortedSet
            ** toImmutableSortedSetBy
            ** toList
            ** toMap
            ** toSet
            ** toSortedBag
            ** toSortedBagBy
            ** toSortedList
            ** toSortedListBy
            ** toSortedMap
            ** toSortedMapBy
            ** toSortedSet
            ** toSortedSetBy
            ** toString
            * Aggregating 📊
            ** aggregateBy
            ** aggregateInPlaceBy
            ** injectInto
            ** injectIntoDouble
            ** injectIntoFloat
            ** injectIntoInt
            ** injectIntoLong
            ** reduce
            ** reduceBy
            ** reduceInPlace
            ** sumByDouble
            ** sumByFloat
            ** sumByInt
            ** sumByLong
            ** sumOfDouble
            ** sumOfFloat
            ** sumOfInt
            ** sumOfLong
            ** summarizeDouble
            ** summarizeFloat
            ** summarizeInt
            ** summarizeLong
            * Counting 🔢
            ** count
            ** countBy
            ** countByEach
            ** countByWith
            ** countWith
            ** size
            * Testing 🧪
            ** allSatisfy
            ** allSatisfyWith
            ** anySatisfy
            ** anySatisfyWith
            ** contains
            ** containsAll
            ** containsAllArguments
            ** containsAllIterable
            ** containsAny
            ** containsAnyIterable
            ** containsBy
            ** containsNone
            ** containsNoneIterable
            ** isEmpty
            ** noneSatisfy
            ** noneSatisfyWith
            ** notEmpty
            * Transforming 🦋
            ** collect
            ** collectBoolean
            ** collectByte
            ** collectChar
            ** collectDouble
            ** collectFloat
            ** collectIf
            ** collectInt
            ** collectLong
            ** collectShort
            ** collectWith
            ** flatCollect
            ** flatCollectBoolean
            ** flatCollectByte
            ** flatCollectChar
            ** flatCollectDouble
            ** flatCollectFloat
            ** flatCollectInt
            ** flatCollectLong
            ** flatCollectShort
            ** flatCollectWith
            ** zip
            ** zipWithIndex
            * Iterating 🔄
            ** asLazy
            ** each
            ** forEach
            ** tap
            * Finding 🔎
            ** detect
            ** detectIfNone
            ** detectOptional
            ** detectWith
            ** detectWithIfNone
            ** detectWithOptional
            ** getAny
            ** getFirst
            ** getLast
            ** getOnly
            ** max
            ** maxBy
            ** maxByOptional
            ** maxOptional
            ** min
            ** minBy
            ** minByOptional
            ** minOptional
            * Grouping 🏘️
            ** chunk
            ** groupBy
            ** groupByAndCollect
            ** groupByEach
            ** groupByUniqueKey
            * Filtering 🚰
            ** partition
            ** partitionWith
            ** reject
            ** rejectWith
            ** select
            ** selectInstancesOf
            ** selectWith
            @endmindmap""", mindmap);
}
```

The `CategoryIndex` class is a new type in Eclipse Collections test-util jar. It will be available to use in the Eclipse Collections 14.0 release. The method `categoryMethods` returns `ImmutableSetMultimap<MethodCategory, Method>`.

The following is an example of how a mermaid diagram can be created for `RichIterable`.

```c
@Test
public void mermaidMindMap()
{
    CategoryIndex categoryIndex = CategoryIndex.fromClass(RichIterable.class);
    MutableSortedSetMultimap<MethodCategory, String> mindmapIndex =
            categoryIndex.categoryMethods()
                    .collectKeyMultiValues(
                            Functions.identity(),
                            Method::getName,
                            Multimaps.mutable.sortedSet.of(
                                    Comparator.<String>naturalOrder()));
    String startMindMap = """
            [mermaid]
            ....
            mindmap
              root((RichIterable))
            """;

    StringBuilder builder = new StringBuilder();
    mindmapIndex.forEachKeyMultiValues(
            (c, r) -> {
                builder.append("    " + c.toString() + "\n");
                r.forEach(m -> builder.append("      " + m + "\n"));
            });

    String endMindMap = """
            ....""";

    String mindmap = startMindMap + builder.toString() + endMindMap;

    assertEquals("""
            [mermaid]
            ....
            mindmap
              root((RichIterable))
                Converting 🔌
                  appendString
                  into
                  makeString
                  toArray
                  toBag
                  toBiMap
                  toImmutableBag
                  toImmutableBiMap
                  toImmutableList
                  toImmutableMap
                  toImmutableSet
                  toImmutableSortedBag
                  toImmutableSortedBagBy
                  toImmutableSortedList
                  toImmutableSortedListBy
                  toImmutableSortedSet
                  toImmutableSortedSetBy
                  toList
                  toMap
                  toSet
                  toSortedBag
                  toSortedBagBy
                  toSortedList
                  toSortedListBy
                  toSortedMap
                  toSortedMapBy
                  toSortedSet
                  toSortedSetBy
                  toString
                Aggregating 📊
                  aggregateBy
                  aggregateInPlaceBy
                  injectInto
                  injectIntoDouble
                  injectIntoFloat
                  injectIntoInt
                  injectIntoLong
                  reduce
                  reduceBy
                  reduceInPlace
                  sumByDouble
                  sumByFloat
                  sumByInt
                  sumByLong
                  sumOfDouble
                  sumOfFloat
                  sumOfInt
                  sumOfLong
                  summarizeDouble
                  summarizeFloat
                  summarizeInt
                  summarizeLong
                Counting 🔢
                  count
                  countBy
                  countByEach
                  countByWith
                  countWith
                  size
                Testing 🧪
                  allSatisfy
                  allSatisfyWith
                  anySatisfy
                  anySatisfyWith
                  contains
                  containsAll
                  containsAllArguments
                  containsAllIterable
                  containsAny
                  containsAnyIterable
                  containsBy
                  containsNone
                  containsNoneIterable
                  isEmpty
                  noneSatisfy
                  noneSatisfyWith
                  notEmpty
                Transforming 🦋
                  collect
                  collectBoolean
                  collectByte
                  collectChar
                  collectDouble
                  collectFloat
                  collectIf
                  collectInt
                  collectLong
                  collectShort
                  collectWith
                  flatCollect
                  flatCollectBoolean
                  flatCollectByte
                  flatCollectChar
                  flatCollectDouble
                  flatCollectFloat
                  flatCollectInt
                  flatCollectLong
                  flatCollectShort
                  flatCollectWith
                  zip
                  zipWithIndex
                Iterating 🔄
                  asLazy
                  each
                  forEach
                  tap
                Finding 🔎
                  detect
                  detectIfNone
                  detectOptional
                  detectWith
                  detectWithIfNone
                  detectWithOptional
                  getAny
                  getFirst
                  getLast
                  getOnly
                  max
                  maxBy
                  maxByOptional
                  maxOptional
                  min
                  minBy
                  minByOptional
                  minOptional
                Grouping 🏘️
                  chunk
                  groupBy
                  groupByAndCollect
                  groupByEach
                  groupByUniqueKey
                Filtering 🚰
                  partition
                  partitionWith
                  reject
                  rejectWith
                  select
                  selectInstancesOf
                  selectWith
            ....""", mindmap);

}
```

I like to explore possibilities using unit tests. It leaves the code executable and easier to understand in the example. The mind map visualizations for `RichIterable` need more sophisticated approaches to be explorable. This is what the mermaid visualization looks like in IntelliJ using AsciiDoc with the preview feature. I broke the method categories down further manually to provide smaller chunks.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*sEXq4CxZeM3Yw58b-gkjbQ.png)

RichIterable by method categories in mermaid

If you want to see either the plantuml or mermaid output, you can copy and paste the assertion text for the specific format in a tool that will display them.

## Reveal the Reasoning

With the reality of more developers using AI to generate code, it is important to have tools that can help us understand the code that is generated without having to read line by line through the source. Method Categories can help show how the types that AI generates are organized. If JavaDoc is updated to generate mind maps or at least to visualize classes into method categories and then methods, without all of the endless scrolling, then it could be more useful as a tool for understanding source code that is generated. The following shows what we have been doing in Eclipse Collections to make JavaDoc in its current form more easily explorable. We generate JavaDoc at the top of each of our interfaces so that we can see the forest for the trees.

Here is an example of JavaDoc wehave generated from method categories for `ListIterable`.

![](https://miro.medium.com/v2/resize:fit:2000/format:webp/1*IKZMF1IKAf7UI1PxZNz65w.png)

Class Level JavaDoc showing all of the methods in ListIterable grouped by Method Categories

The `ListIerable` type is little under 500 lines of code. It’s easier to comprehend the interface and the methods it provides or overrides by organzing them into eight method categories. The `Filtering` and `Transformaing` categories have the largest number of methods, and we can see them all in one place with method names and parameter types with active JavaDoc links.

Thanks for reading! I hope the free [Kindle copy of “Eclipse Collections Categorically”](https://www.amazon.com/Eclipse-Collections-Categorically-Level-programming-ebook/dp/B0FFM5MHBV/) **(offer only on December 15, 2026)** and the knowledge of method categories serves you well in understanding the code you create in your software. The method category strategy has proven effective for the Eclipse Collections library.

*I am the creator of and committer for the* [*Eclipse Collections*](https://github.com/eclipse/eclipse-collections) *OSS project, which is managed at the* [*Eclipse Foundation*](https://projects.eclipse.org/projects/technology.collections)*. Eclipse Collections is open for* [*contributions*](https://github.com/eclipse/eclipse-collections/blob/master/CONTRIBUTING.md)*. I am the author of the book,* [*Eclipse Collections Categorically: Level up your programming game*](https://a.co/d/eONZCR7)*.*
