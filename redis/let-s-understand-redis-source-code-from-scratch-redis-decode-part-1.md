---
title: "Let's Understand Redis Source Code From Scratch- Redis Decode Part 1"
source: "https://sushantdhiman.dev/blog/redis-decode-1/"
author:
published: 5 December 2026 · 12 min read
created: 2026-12-12
description:
tags:
  - "clippings"
---

> [!summary]
> Part 1 of a series reading the source of Redis v0.1 from 2009, published in antirez's historical-redis-versions repository. It outlines the subsystems (the `ae.c` event library, `anet.c` networking, the `dict.c` hash table, and the `adlist.c`/`sds.c` utilities) and then walks through server bootup and configuration in `redis.c`. Later parts are planned for the event loop and for networking, the dictionary, and command processing.

Recently I came across a very interesting repository. This repository was created last year by the creator of Redis, and it contains source code from Redis version v0.1 which was written in 2009. So I spent a few days reading the source code and understanding how it works, and I am here with this post to explain it to you.

### Why Understand Redis 2009 Source Code?

The first question that might arise in your mind is why should someone read the source code of software that was built more than a decade ago? If you are someone who is genuinely interested in engineering like me, and want to know how one of the most popular software was created in its early days and what decisions were taken and why those decisions were taken just follow along.

### Overview

We cannot discuss each and everything in just one post, so I am planning to create a series of posts where in each of the post these are the things that we are going to talk about:

| Post | Content |
| --- | --- |
| This Post | Overview + Redis server bootup |
| Part 2 | Redis Event Loop (Heart of Redis) |
| Part 3 | Redis Networking + Dictionary + Command Processing |

### Prerequisites

- Ability to understand C language (basic)
- Willingness to explore source code along with reading this post.

### Clone Source Code

Clone 2009 Redis source code from [GitHub](https://github.com/antirez/historical-redis-versions) and open folder **redis-25-feb-2009**.

### Redis Subsystems

Redis is divided into several subsystems. Each subsystem Is responsible for its own task that contributes to a complete key value store. These subsystems include:

#### AE - Asynchronous Event (ae.c)

This subsystem is responsible for providing asynchronous event handling in Redis. You might have heard that Redis is single-threaded, but still it can handle thousands of connections at the same time without creating a new thread for each connection, and everything happens inside one single OS thread. This is the magic that happens inside the source code file **ae.c**. We are going to discuss this very deeply in our next post, but for the beginning, we do not need to know how it actually works and is implemented.

#### ANET - Asynchronous Networking (anet.c)

As its name suggests, this system is responsible for all the networking-related things. It accepts TCP connections from the client and handover them to the command processor that executes the command given by the client. All this happens in an asynchronous manner by utilising Redis own asynchronous event library that we talked about in the above paragraph.

#### DICT - Dictionary (dict.c)

This system is responsible for storing and retrieving data in Redis hash table very efficiently. When you do set or get command in Redis, this is the point where actual data is stored and sent back to the client. We will dive deeply into this file in the next part of this series.

#### Utilities & Structures

This system consists of several minor subsystems that act as utilities for Redis operations. It consists of a doubly linked list. That redis used to store active client connections and few other things. Another functionality this provides is a simple dynamic string library that is a more efficient way to handle strings in the C programming language. We will also see why Redi does not use native strings provided by the C language and instead uses a library for string-related tasks.

Source code for this system is defined inside **adlist.c** and **sds.c**.

### Let’s Dive Into Code

Open the file **redis.c** and go to the main function. This is the file that is executed firstly when the Redis server is started. In the main function you will find the following code. Let’s understand it one by one.

```c
int main(int argc, char **argv) {
    REDIS_NOTUSED(argc);
    REDIS_NOTUSED(argv);

    initServer();
    if (aeCreateFileEvent(server.el, server.fd, AE_READABLE,
        acceptHandler, NULL, NULL) == AE_ERR) oom("creating file event");
    aeMain(server.el);
    aeDeleteEventLoop(server.el);
    return 0;
}
```

**REDIS\_NOTUSED** is a macro to ignore unused variable warnings by the compiler.

**initServer** is the function that sets up all the configuration for the Redis server and starts the server and a cron. Following is the code inside this function; let’s go through it.

```c
static void initServer() {
    int j;

    signal(SIGHUP, SIG_IGN);
    signal(SIGPIPE, SIG_IGN);

    server.dbnum = REDIS_DEFAULT_DBNUM;
    server.port = REDIS_SERVERPORT;
    server.clients = listCreate();
    server.objfreelist = listCreate();
    createSharedObjects();
    server.el = aeCreateEventLoop();
    server.dict = malloc(sizeof(dict*)*server.dbnum);
    if (!server.dict || !server.clients || !server.el || !server.objfreelist)
        oom("server initialization"); /* Fatal OOM */
    server.fd = anetTcpServer(server.neterr, server.port, NULL);
    if (server.fd == -1) {
        redisLog(REDIS_WARNING, "Opening TCP port: %s", server.neterr);
        exit(1);
    }
    for (j = 0; j < server.dbnum; j++) {
        server.dict[j] = dictCreate(&sdsDictType,NULL);
        if (!server.dict[j])
            oom("server initialization"); /* Fatal OOM */
    }
    server.verbosity = REDIS_DEBUG;
    server.cronloops = 0;
    server.maxidletime = REDIS_MAXIDLETIME;
    server.bgsaveinprogress = 0;
    server.lastsave = time(NULL);
    server.dirty = 0;
    server.saveparams = NULL;
    server.saveparamslen = 0;
    appendServerSaveParams(60*60,1);
    appendServerSaveParams(300,100);
    appendServerSaveParams(60,10000);
    aeCreateTimeEvent(server.el, 1000, serverCron, NULL, NULL);
    redisLog(REDIS_NOTICE,"Server started");
    if (loadDb("dump.rdb") == REDIS_OK)
        redisLog(REDIS_NOTICE,"DB loaded from disk");
    serverCron(NULL,0,NULL);
}
```

This function is setting up configuration on a global Redis server struct that is defined in the redis.c file itself, and it looks like this.

```c
/* Global server state structure */
struct redisServer {
    int port;
    int fd;
    dict **dict;
    long long dirty;            /* Number of change since last successfuly disk save */
    list *clients;
    char neterr[ANET_ERR_LEN];
    aeEventLoop *el;
    int verbosity;
    int cronloops;
    int maxidletime;
    int dbnum;
    list *objfreelist;          /* A list of freed objects to avoid malloc() */
    int bgsaveinprogress;
    time_t lastsave;
    struct saveparam *saveparams;
    int saveparamslen;
};
```

Here is what each member of struct means.

| port | Redis server port. |
| --- | --- |
| fd | File Descriptor for Redis TCP server. |
| \*\*dict | A pointer to dictionary array. |
| dirty | Number of change since last successfuly disk save. |
| \*clients | A doubly linked list for all the connected clients. |
| neterr | Arrary for holding networking errors. |
| \*el | Pointer to event loop. Redis Async Library |
| verbosity | Tells redis how much detailed logs to produce. |
| cronloops | Integer telling how many times redis cron already ran. |
| maxidletime | Maximum time a client can remain idle before closing connection. |
| dbnum | Which redis db to use? There are 16 by default. |
| objfreelist | Stores freed objects for reusing them. Improve perofrmance by eliminating memory allocations. |
| bgsaveinprogress | Tells if background disk based data persistence is in progress. |
| lastsave | Time when was last data persistence happened. |
| saveparams | Parameters that tell when redis should automatically trigger backgroun snapshot (persistence) |
| saveparamslen | Length of saveparams |

**Related Post**
[Designing Data Intensive Applications in a Nutshell](https://sushantdhiman.dev/blog/designing-data-intensive-applications-in-a-nutshell/)

So most of the configuration is set from the constants that are defined in the code itself. That’s why I am going to focus on important things only, and you can just explore this source code yourself to understand this constant. By the way, these constants are mostly straightforward and explain themselves by name.

A LITTLE PAUSE

## Want Part 2 Directly In Your Inbox?

I write about what I learn, build, and explore in software engineering. Get 2nd part of this post when is release and my latest articles to your inbox every weekend.

✓ 2 - 4 Emails a Month ✓ No generic tech news

<iframe src="https://sushantdhiman.substack.com/embed?transparent=1" frameborder="0"></iframe>

**server.clients** and **server.objfreelist** is initialised to an empty double-linked list with the help of the **listCreate()** function. Source code does not define the type of doubly linked list because every DLL created in Redis has a type of **void** \* pointer. Which just defines a universal pointer type that can be recast to the original type by type casting. For those who do not have enough understanding of C, think of this as a universal pointer that says, ‘Give me any data; I will point to it,’ and you can later convert it to any data type that you want.

```c
server.el = aeCreateEventLoop();
```

**el** is initialized to redis event loop. As of now just understand that event loop is way to handle more than one connection in a single thread at a type. We will discuss more about it in next post.

Then we allocate memory for the dictionary on the **server.dict**. Note that currently we have only allocated memory and not actually created a hash table-based dictionary.

Then we have an important line of code.

```c
server.fd = anetTcpServer(server.neterr, server.port, NULL);
```

This code is responsible for starting a TCP server and returning the file descriptor of TCP Server.

**What is a file descriptor?**
In Linux everything is a file. Linux treats everything as a file. So your text document, directories, hardware devices and even TCP sockets and clients are also files. A file descriptor is a unique non-negative number that points to an open resource in Linux.

So if you open a TCP server, you get a File Descriptor (FD) for it. If a client connects to your server, the client gets its own FD. You need to write a response to the client; you will need the client’s FD.

[Read more about file descriptors.](https://stackoverflow.com/questions/5256599/what-are-file-descriptors-explained-in-simple-terms)

Let’s see what **anetTcpServer()** contains.

```c
int anetTcpServer(char *err, int port, char *bindaddr)
{
    int s, on = 1;
    struct sockaddr_in sa;

    if ((s = socket(AF_INET, SOCK_STREAM, 0)) == -1) {
        anetSetError(err, "socket: %s\n", strerror(errno));
        return ANET_ERR;
    }
    if (setsockopt(s, SOL_SOCKET, SO_REUSEADDR, &on, sizeof(on)) == -1) {
        anetSetError(err, "setsockopt SO_REUSEADDR: %s\n", strerror(errno));
        close(s);
        return ANET_ERR;
    }
    sa.sin_family = AF_INET;
    sa.sin_port = htons(port);
    sa.sin_addr.s_addr = htonl(INADDR_ANY);
    if (bindaddr) inet_aton(bindaddr, &sa.sin_addr);

    if (bind(s, (struct sockaddr*)&sa, sizeof(sa)) == -1) {
        anetSetError(err, "bind: %s\n", strerror(errno));
        close(s);
        return ANET_ERR;
    }
    if (listen(s, 5) == -1) {
        anetSetError(err, "listen: %s\n", strerror(errno));
        close(s);
        return ANET_ERR;
    }
    return s;
}
```

This is a very standard TCP server code in which we are starting a TCP server on the given port and address, which is usually localhost, and returning its file descriptor.

This file descriptor will be later used for networking-related stuff such as accepting clients in an asynchronous manner using our event loop library. Next thing we can see is that there is a loop that runs 16 times and creates 16 different dictionary objects and assigns those objects to the server.dict array.

```c
for (j = 0; j < server.dbnum; j++) {
    server.dict[j] = dictCreate(&sdsDictType,NULL);
    if (!server.dict[j])
        oom("server initialization"); /* Fatal OOM */
}
```

**Related Post**
[Data Replication In Distributed Systems | Implement Raft From Scratch](https://sushantdhiman.dev/blog/raft/)

But the question that arises is why there are 16 different dictionaries. Well, this is not an architecture limit; instead, when the creator of Redis was creating this, he just wanted to isolate data by logical namespacing. You can use dictionary zero for production and dictionary one for staging. What I am trying to say is that this is not hard architecture; it was just created for convenience. Most of the time you are using dictionary zero because you did not change it, and zero is the default.

Then there is another interesting piece of code.

```c
appendServerSaveParams(60*60,1);
appendServerSaveParams(300,100);
appendServerSaveParams(60,10000);
```

Save Params is a configuration that tells Redis when to snapshot in-memory data and store it on disk. These function calls are setting up saving parameters. It is essentially saying that.

| Argument | Meaning |
| --- | --- |
| (3600, 1) | Save if at least 1 key changes within 1 hour |
| (300, 100) | Save if at least 100 keys change within 5 minutes |
| (60, 10000) | Save if at least 10,000 keys change within 1 minute |

A LITTLE PAUSE

## Want Part 2 Directly In Your Inbox?

I write about what I learn, build, and explore in software engineering. Get 2nd part of this post when is release and my latest articles to your inbox every weekend.

✓ 2 - 4 Emails a Month ✓ No generic tech news

<iframe src="https://sushantdhiman.substack.com/embed?transparent=1" frameborder="0"></iframe>

Note that saving is not happening inside these function calls. These are just setting configuration and telling when to save.

Now focus on this very important line of code.

```c
aeCreateTimeEvent(server.el, 1000, serverCron, NULL, NULL);
```

This line of code is asking the Redis asynchronous event library (event loop) to run a function named **serverCron** every 1000 milliseconds. Don’t get confused on how this function will be executed every 1000 ms and what these two NULLs are. This is a part of the Redis event loop, and we will discuss this in detail in the next part. For now just make sure to understand that serverCron will run every 1000 ms, and these are the tasks it will perform.

- Trigger automatic snapshots.
- Delete expired keys.
- Close timed-out connections.
- Increase hash table (dictionary) size if required.
- Logging and server stats.

In the next line we are again calling the serverCron function just after starting the server. It was called by accident and later fixed. You can just ignore it.

Our **initServer** function is now completed. It started TCP server, initialized data structures required by redis and started a cron.

**Related Post**
[Database Indexing Isn't Magic. Understand It From Scratch](https://sushantdhiman.dev/blog/database-index-from-scratch/)

Now let’s go back to **main** function.

```c
int main(int argc, char **argv) {
    REDIS_NOTUSED(argc);
    REDIS_NOTUSED(argv);

    initServer();
    if (aeCreateFileEvent(server.el, server.fd, AE_READABLE,
        acceptHandler, NULL, NULL) == AE_ERR) oom("creating file event");
    aeMain(server.el);
    aeDeleteEventLoop(server.el);
    return 0;
}
```

Next thing we are doing is registering an event in our event loop using following code.

```c
if (aeCreateFileEvent(server.el, server.fd, AE_READABLE,
        acceptHandler, NULL, NULL) == AE_ERR) oom("creating file event");
```

We are telling the Redis event loop to monitor our TCP server file descriptor, and when it becomes readable, run a function named **acceptHandler**. Our TCP server will become readable when a client connects to it. At this point we have only registered the readable event. Actual event processing will start with the next line of code.

```c
aeMain(server.el);
```

Our event loop will monitor several clients at the same time. So the **aeMain** function will process a client whenever it is ready with its data instead of waiting on 1 client. This will run forever until you press CTRL + C to stop the Redis server.

```c
aeDeleteEventLoop(server.el);
```

At last we are just freeing the memory that we allocated during the entire program execution.

### Networking Take Over

That’s where server startup and configuration code are complete, and networking and the event loop take over from here. I’ll be discussing those things in the next posts. As I don’t want to make this post very big and confusing.

### That’s It For Now

If you came reading this long, you might be interested in the next post. Give me some time, and I’ll write a post on how the Redis event library works. Until then, you can connect with me on LinkedIn or X and share this post with your friends.

Thank You.

### Everyone's Vibecoding. I Focus On Engineering

I care about more than making software work. I want to understand why it works. I write about backend systems, databases, distributed systems, networking and low-level engineering. Let's spend weekends learning something new and becoming better engineers together. Get my latest posts in your inbox every weekend, for free.

**4–8 emails a month. No Spamming**
