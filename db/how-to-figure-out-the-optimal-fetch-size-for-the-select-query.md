---
title: "How to figure out the optimal fetch size for the select query"
source: "https://stackoverflow.com/questions/30730383/how-to-figure-out-the-optimal-fetch-size-for-the-select-query"
author:
  - "[[KKO]]"
  - "[[ibre5041]]"
  - "[[user207421]]"
  - "[[Mark Rotteveel]]"
  - "[[Jean de Lavarene]]"
  - "[[Justin Cave]]"
  - "[[przemek hertel]]"
  - "[[Stephan]]"
  - "[[Nirmala]]"
published: 2015-06-09
created: 2026-12-04
description: "In JDBC the default fetch size is 10, but I guess that's not the best fetch size when I have a million rows. I understand that a fetch size too low reduces performance, but also if the fetch size i..."
tags:
  - "clippings"
---

> [!summary]
> A Stack Overflow question asking how to pick the best JDBC fetch size for a million-row SELECT and whether it costs memory on the database side. The captured comments note that JDBC itself has no default fetch size (0 lets the driver choose; Oracle's driver fetches 10 rows at a time), that the setting mainly trades network round-trips against client memory, and that there is no universal optimum — it depends on the query, row size, driver and latency. Only the question and its comments were clipped; the answers are not in this note.

This question shows research effort; it is useful and clear

21

This question does not show any research effort; it is unclear or not useful

Save this question.

Show activity on this post.

In JDBC the default fetch size is 10, but I guess that's not the best fetch size when I have a million rows. I understand that a fetch size too low reduces performance, but also if the fetch size is too high.

How can I find the optimal size? And does this have an impact on the DB side, does it chew up a lot of memory?

[Share](https://stackoverflow.com/q/30730383)

Short permalink to this question

[Improve this question](https://stackoverflow.com/posts/30730383/edit)

Follow this question to receive notifications

asked Jun 9, 2015 at 11:11

[KKO](https://stackoverflow.com/users/2367912/kko)

1,943 3 gold badges27 silver badges37 bronze badges

5

- It does not chew up any memory. Oracle uses producer-consumer design pattern so resulting rows are generated on request(when you call fetch). Setting fetch size is supposed to reduce number of round-trips between the database and the application. I'm not sure about JDBC but at least in OCI you can also specify the size of receiving buffer in bytes(megabytes).

	ibre5041

	– [ibre5041](https://stackoverflow.com/users/ibre5041 "5,344 reputation")

	2015-06-09 11:46:35 +00:00

	[Commented Jun 9, 2015 at 11:46](#comment49518333_30730383)
- The default value is [zero](http://docs.oracle.com/javase/7/docs/api/java/sql/Statement.html#setFetchSize\(int\)).

	user207421

	– [user207421](https://stackoverflow.com/users/user207421 "312,248 reputation")

	2015-06-09 11:55:26 +00:00

	[Commented Jun 9, 2015 at 11:55](#comment49518695_30730383)
- here it says "By default, when Oracle JDBC executes a query, it receives the result set 10 rows at a time from the database cursor. " [docs.oracle.com/cd/A87860\_01/doc/java.817/a83724/resltse5.htm](http://docs.oracle.com/cd/A87860_01/doc/java.817/a83724/resltse5.htm)

	KKO

	– [KKO](https://stackoverflow.com/users/2367912/kko "1,943 reputation")

	2015-06-09 12:19:55 +00:00

	[Commented Jun 9, 2015 at 12:19](#comment49519745_30730383)
- JDBC doesn't have a default fetch size. It is up to the individual drivers. And there is no "optimal" fetch size. It depends on the query and how you process your results (and the database you use, the latency of the connection, etc). It is also a trade off between time and memory.

	Mark Rotteveel

	– [Mark Rotteveel](https://stackoverflow.com/users/mrotteveel "110,574 reputation")

	2015-06-09 14:16:48 +00:00

	[Commented Jun 9, 2015 at 14:16](#comment49525562_30730383)
- @EJP The value `0` for `fetchSize` means that the driver is free to choose his own default (although the driver is free to ignore your hint if you set it to anything other than `0` as well).

	Mark Rotteveel

	– [Mark Rotteveel](https://stackoverflow.com/users/mrotteveel "110,574 reputation")

	2015-06-09 14:19:42 +00:00

	[Commented Jun 9, 2015 at 14:19](#comment49525704_30730383)

[Add a comment](# "Use comments to ask for more information or suggest improvements. Avoid answering questions in comments.") |
