# POWA vs. The Badger 

## Comparing perfomance impact of pgBadger and POWA


### In a nutshell

__Universal Law__: Any performance monitoring tool will have a negative impact on the perfomance of what it's watching. The big question is to know wether or not your performance tool is worth its cost on performance. 

Speaking of PostgreSQL: If you want to use pgBadger you need to log all queries ( for instance by setting ``log_min_duration_statement = 0`` ) and you will experience the so-called "logging overhead". If you're using POWA to get real-time stats of your SQL traffic, it will also put more pressure on PostgreSQL and decrease it performance.

Basically our tests show that:

* With pgBadger, you may experience a decrease of -10% of the transaction per second (TPS) rate. This is not due to pgBadger itself but to the logging overhead of PostgreSQL (see links below for more details)

* With POWA, you may experience a decrease of -2% and -6% of the transaction per second (TPS) rate due most to the pg_stat_statement overhead.

All in all, we strongly feel that the performance impact of POWA and pgBadger is nothing compared to being in the dark and not knowing what is running on your database server.

## The benchmark

### Hardware

* Intel(R) Core(TM) i5-2520M CPU @ 2.50GHz 
* 8GB of RAM
* SSD drives
* shared_buffers = 1GB


### 3 scenarios

We defined scenarios 

* A : a PostgreSQL instance without any query logging and without POWA
* B : a PostgreSQL instance with ``log_min_duration_statement = 0``
* C : a PostgreSQL instance with POWA with pg_stat_statement

### 2 test runs

We prepare the data like this:

* Test 1 = ``pgbench -i -s 100 pgbench``
* Test 2 = ``pgbench -i -s 10 pgbench``

Then we ran the test on each scenario with:

``pgbench -c10 -j5 -T60 -v  pgbench``

Note that we also ran ``vacuumdb -f -z pgbench`` before each test otherwise the result won't mean anything.

### Results (in TPS)

       |  A   | B     |  C
-------|------|-------|----
Test 1 |24215 | 21459 | 22585
Test 2 |25284   | 22446  | 24730

Which gives us this wonderfull graph:


![performance impact of pgBadger and POWA](https://dalibo.github.io/powa/img/powa_vs_pgbadger.png)

## Disclaimer

This benchmark is not here to tell you that POWA is a better tool than pgBadger. These are 2 very different tools that will provide different reports. Moreover the PostgreSQL log collector (``log_min_duration_statement``) and ``pg_stat_statement`` are not the same thing at all (for instance ``pg_stat_statement`` will truncate request after 1024 characters).

By the way the test itself is runned with pgBench which is not even barely close to a real-life usage. There may be some usecases were ``pgBadger+log_min_duration_statement`` has less negative impact then  ``POWA``+``pg_stat_statement``.

What this benchmark  proves is simply that neither POWA, nor pgBadger have a significant performance decrease compared to the help they will provide. 

And of course: **Do not believe this benchmark ! Make your own !**

![](https://cdn-images.xda-developers.com/direct/1/7/8/7/8/1/9/forumrunner201212301151.jpg)


## Links

* http://www.depesz.com/2013/09/05/what-is-the-overhead-of-logging/
* http://pgsnaga.blogspot.fr/2011/10/performance-impact-of-pgstatstatements.html