---
title: "Is Parallel Programming Hard, And, If So, What Can You Do About It?"
source: "https://www.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html"
author:
published:
created: 2026-12-15
description:
tags:
  - "clippings"
---

> [!summary]
> The download page for Paul E. McKenney's free book on parallel programming, hosted on kernel.org. It links the current release (v2026.06.21a) as double-column, single-column and ebook PDFs, along with older versions back to the first edition. It also points to the git tree and mailing list for contributions and feedback.

The current version is [v2026.06.21a \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.2026.06.21a.pdf) ([single-column format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-1c.2026.06.21a.pdf), [ebook format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-eb.2026.06.21a.pdf), [change log](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/Changes.2026.06.21a.txt)).

The default double-column format is easiest on both the trees and the eyes in paperback book form. The single-column format works well on large-format ebook readers. Smartphones and smaller ebook readers get better results with the ebook format.

If you would like a dead-tree copy, please feel free to use any of a number of internet-accessible printing services, or you can find dead-tree copies of the first edition [here](https://www.lulu.com/shop/paul-e-mckenney/is-parallel-programming-hard-and-if-so-what-can-you-do-about-it-first-bw-print-edition/paperback/product-21562459.html). If you would like a fancy dead-tree copy, here is some shiny artwork for [front](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/r-2014-Book-cover-front.pdf) and [back](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/r-2014-Book-cover-back.pdf) covers, courtesy of Melissa Broussard. The older cover art is still available for those who prefer the classic look ([front](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/CoverFront.jpg) and [back](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/CoverBack.jpg)).

Contributions are welcome, and to that end, a public git tree may be found at:

`git://git.kernel.org/pub/scm/linux/kernel/git/paulmck/perfbook.git`.

This git tree also provides an up-to-date version for those who are too impatient to wait for the next release. Those who are also too impatient to set up the LaTeX build environment can avail themselves of Leonardo Brás's gitlab CI flow for [current PDFs](https://gitlab.com/linux-kernel/perfbook/-/jobs/artifacts/master/browse?job=generate_pdfs) and also for [older PDFs](https://gitlab.com/linux-kernel/perfbook/-/artifacts).

There is an email list (perfbook@vger.kernel.org, [subscribe here](https://vger.kernel.org/vger-lists.html#perfbook)) for feedback, patches, review, and discussions. Please see the end of Chapter 1 of the book itself for more information.

[Older versions](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-e2.html) are available as well:

- [v2025.12.18a \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.2025.12.18a.pdf) ([single-column format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-1c.2025.12.18a.pdf), [ebook format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-eb.2025.12.18a.pdf), [change log](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/Changes.2025.12.18a.txt)).
- [v2024.12.27a \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.2024.12.27a.pdf) ([single-column format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-1c.2024.12.27a.pdf), [ebook format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-eb.2024.12.27a.pdf), [change log](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/Changes.2024.12.27a.txt)).
- [v2023.06.11a \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.2023.06.11a.pdf) ([single-column format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-1c.2023.06.11a.pdf), [ebook format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-eb.2023.06.11a.pdf), [change log](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/Changes.2023.06.11a.txt)).
- [v2022.09.25a \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.2022.09.25a.pdf) ([single-column format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-1c.2022.09.25a.pdf), [ebook format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-eb.2022.09.25a.pdf), [change log](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/Changes.2022.09.25a.txt)).
- [v2021.12.22a \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.2021.12.22a.pdf) ([single-column format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-1c.2021.12.22a.pdf), [ebook format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-eb.2021.12.22a.pdf), [change log](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/Changes.2021.12.22a.txt)).
- [v2021.03.21a \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-e2.pdf) ([single-column format \[PDF\]](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-1c-e2.pdf), [change log](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/Changes.2021.03.21a.txt)), AKA second edition.

The second edition, and versions leading up to it, are available [here](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-e2.html).

The first edition and older versions are available [here](https://kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook-e1.html).

New releases should appear three to four times a year, give or take. This work is covered by the terms of the [Creative Commons Attribution-Share Alike 3.0 United States license](https://creativecommons.org/licenses/by-sa/3.0/us/).
